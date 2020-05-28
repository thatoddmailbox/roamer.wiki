A lot of the concepts described on the other pages can be somewhat abstract. This example tries to cover everything you'll need to know to use roamer in your own project, and how to recover from errors that might occur.

You're encouraged to follow along. Make sure you've [installed roamer](https://github.com/thatoddmailbox/roamer/wiki/Installation) and set up a MySQL database. You'll want to create a new database in MySQL, and create a new user that has permission to create and modify tables on the database.

# Initial setup

Let's say you're bulding an app that needs to keep track of user accounts, and you want to use roamer. To get started, open a terminal window and `cd` into the folder containing your project. Then, run `roamer init`.

You'll see a few new files and folders: `roamer.toml`, `roamer.local.toml`, and `migrations/`.

The first, `roamer.toml`, is your _project config_. This contains overall settings for your project, and apply to everyone who works on it. By default, it declares the migration directory and the minimum version of roamer required for your project.

The second, `roamer.local.toml`, is your _local config_. This contains settings describing how to connect to the database you're using. Since this will differ from person-to-person (and even from computer-to-computer), you'll want to make sure that this does not get added to any version control system you might be using. For example, if you're using `git`, you'll want to add `roamer.*.toml` to your `.gitignore`. 

You should take some time to update the `roamer.local.toml` file with your connection details. You'll want to change the `DSN` setting, and it should be pretty clear what to replace from the default, though you can always refer [to the DSN documentation](https://github.com/go-sql-driver/mysql#dsn-data-source-name) if you need to.

Finally, there's the `migrations/` folder. This is where your [migrations](https://github.com/thatoddmailbox/roamer/wiki/Migrations) go, and we'll talk more about that in a bit.

# Creating a migration

Now, let's create the `users` table. Instead of doing this by hand, we'll create a migration that describes the change we're making. Run `roamer create "Create users table"` to create the new migration, and you should see two new files in the `migrations/` folder: `1590355785_create_users_table_down.sql` and an `1590355785_create_users_table_up.sql`. Your ID number will be different. Together, these make up our new migration. 

Now we have to tell roamer what we're actually doing in the migration. You can change your `_up.sql` file to look like the following:
```sql
-- Description: First stuff
-- Up migration

CREATE TABLE users(
	id		int AUTO_INCREMENT PRIMARY KEY,
	username	text,
	password	text
);
```

This tells roamer what to do when the migration is applied. You also need to tell roamer how to undo the change you made, and this happens in the `_down.sql` file:

```sql
-- Description: First stuff
-- Down migration

DROP TABLE users;
````

Once you've done that, you can go back to your terminal and run `roamer upgrade`:
```
you@computer:~/cool-project$ roamer upgrade
Going [nothing] -> 1590355785 (1 up migration)

Applying up migration 1590355785 - Create users table

The database is now at migration 1590355785.
```

And, if you connect to your database using a MySQL client, you should see your new users table! You can add some rows to this table to test it out.

_work in progress_
