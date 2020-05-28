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
-- Description: Create users table
-- Up migration

CREATE TABLE users(
	id		int AUTO_INCREMENT PRIMARY KEY,
	username	text,
	password	text
);
```

This tells roamer what to do when the migration is applied. You also need to tell roamer how to undo the change you made, and this happens in the `_down.sql` file:

```sql
-- Description: Create users table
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

# Adding a column
Now, let's say you want to add profile pictures to each user, so you need to add a column to the users table. This will require a new migration, so let's do `roamer create "Add profile pictures for users"`. You'll see that, again, there are two new files, `1590366560_add_profile_picture_for_users_up.sql` and `1590366560_add_profile_picture_for_users_down.sql`. You can fill them in with the SQL to add and remove the column:
```sql
-- Description: Add profile picture for users
-- Up migration

ALTER TABLE users ADD COLUMN profile_url text AFTER username;
```
```sql
-- Description: Add profile picture for users
-- Down migration

ALTER TABLE users DROP COLUMN profile_url;
```

In your terminal, you can run `roamer status` to see what's the current state of your database.
```
you@computer:~/cool-project$ roamer status
    ID             Description
@1  1590355785     First stuff
@2  *1590366560    Add profile picture for users

(* = migration has not been applied)
```

You can see the migration from before (which has been applied) and the new migration. Let's apply our new migration with `roamer upgrade`:

```
you@computer:~/cool-project$ roamer upgrade
Going 1590355785 -> 1590366560 (1 up migration)

Applying up migration 1590366560 - Add profile picture for users

The database is now at migration 1590366560.
```

And you should see your new column in the `users` table!

# Reverting a migration
Oh no! You suddenly realized that you've applied this migration too soon, you never updated your app to account for the new column, and it's giving you all sorts of errors!

Don't worry, this is where the down migrations we wrote are helpful. You can run the command `roamer go 1590355785` (make sure to replace this with your ID!) to tell roamer that you want to go back to how things were after the first migration had been applied.
```
you@computer:~/cool-project$ roamer go 1590355785
Going 1590366560 -> 1590355785 (1 down migration)

? You're about to run one or more down migrations, which can result in data loss. Continue? (y/N) y
Applying down migration 1590366560 - Add profile picture for users

The database is now at migration 1590355785.
```

Notice that roamer warns you before running the down migration, since you might have important data in the `profile_url` column that could get lost after the migration.

Once you're ready to apply the migration again, you can run the upgrade command again.

# Recovering from an error
Let's say you want to now add a first and last name column to the users table. Like the earlier examples, you run `roamer create "Add first and last names to users"` and fill in the new SQL files:
```sql
-- Description: Add first and last names to users
-- Up migration

ALTER TABLE users ADD COLUMN first_name text AFTER id;
ALTER TABLE users ADD COLUMN last_name twxt AFTER first_name;
```
```sql
-- Description: Add first and last names to users
-- Down migration

ALTER TABLE users DROP COLUMN first_name;
ALTER TABLE users DROP COLUMN last_name;
```

Whoops! Looks like there's a typo in the up migration. Unfortunately, you don't notice this, and try to upgrade anyways:

```
you@computer:~/cool-project$ roamer upgrade
Going 1590366560 -> 1590376271 (1 up migration)

Applying up migration 1590376271 - Add first and last names to users
There was an error applying migration 1590376271!

Error 1064: You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'twxt AFTER first_name' at line 1

The database may now be in an inconsistent state. The migration has been marked as dirty.
You must connect to the database and manually resolve the issue.
Then, update the roamer_history table and, depending on how you resolved the issue, either delete the migration or set the dirty flag to 0.
```

Oh no, it crashed! That's OK, we can just revert the migration...right?

```
you@computer:~/cool-project$ roamer go 1590366560
One or more migrations are marked as dirty.
It is not safe to apply additional migrations at this time.
For more information, and help resolving the issue, do `roamer status`.
```

_Uh oh._

What happened here is that roamer noticed the error and stopped the migration. Unfortunately, at this point, since it was stopped halfway through, roamer has no way of knowing what state the database is in, and so can't really apply any migrations, up or down. The crashing migration is marked as _dirty_, and, for the safety of your data, roamer will refuse to do anything until you fix the problem by hand.

First, let's fix the error in the up migration, and replace `twxt` with `text`. That still doesn't solve the problem with our database though!

If you connect to the database manually, you can see that the `first_name` column was created, but the migration stopped before the `last_name` column was created. To fix this, we can just remove the `first_name` column, which brings things back to how they were before the migration started.

However, we still have to tell roamer that we fixed the problem. If you look at your database, you should notice there's actually a second table: `roamer_history`. This table is what roamer uses to keep track of what migrations have been applied. If you open that, you can see all three migrations:

![The roamer_history table](./dirty_migration.png)

In this case, since we effectively "undid" the changes of the migration, you'll want to delete that last row (with `dirty` set to 1). Then, you can rerun `roamer upgrade`, and all will be well.

> **Sidenote: What about the other direction?**
>
> If we had gone the other way, adding the `last_name` column to complete the migration by hand, you would instead want to change the dirty value of that row from `1` to `0`.
>
> However, most of the time, it's safer to revert the migration and reapply it. It also makes sure that you actually fix the migration!

# Offsets
There's one last thing that's useful to know. In the previous examples, when we wanted to tell roamer to go to a migration, we used its ID. While this does work, it can be somewhat annoying to keep track of these long IDs, and it's easy to mix them up. That's why roamer also supports a different way of referring to a migration: by its _offset_.

```
you@computer:~/cool-project$ roamer status
    ID             Description
@1  1590355785     First stuff
@2  1590366560     Add profile picture for users
@3  1590376271     Add first and last names to users
```

These offsets start with a `@`, and are shown on the left-hand column. They're sequential and pretty easy to keep track of, and they work wherever an ID is accepted. For example, if we want to revert our most recent migration (and therefore go back to the second one), we could do `roamer go @2`. This is the exact same thing as `roamer go 1590366560`, it's just an easier way of doing it!

`@0` is also a valid offset, and it means "no migrations at all". For example:
```
you@computer:~/cool-project$ roamer go @0
Going 1590376271 -> [nothing] (3 down migrations)

? You're about to run one or more down migrations, which can result in data loss. Continue? (y/N) y
Applying down migration 1590376271 - Add first and last names to users
Applying down migration 1590366560 - Add profile picture for users
Applying down migration 1590355785 - First stuff

The database is now at migration [nothing].
```

And if you check the database now, you'll see that the `users` table is gone.

To learn more about offsets, you can refer to [the Offsets page of this wiki](./Offsets).