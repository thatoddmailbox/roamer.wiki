Let's say you've downloaded a project that uses roamer, and you'd like to set it up to connect to your own database. There are two configuration files: `roamer.toml` (the _project config_) and `roamer.local.toml` (the _local config_). If your project was set up correctly, `roamer.local.toml` should _not_ have been included, since it's specific to everyone who works on the project.

Instead, you'll want to use roamer to generate a new local config. To do so, open a new terminal window, `cd` into your project's directory (which has the project config) and run `roamer setup`.

Then, open the new `roamer.local.toml` file in a text editor. You'll see that this is where you can set the username and password of your database user, and the name and host of the database you're connecting to.

Once you've done that, go back to your terminal and run `roamer status`. If everything worked, you should now see a list of migrations, all of which have not been applied. You can then run `roamer upgrade` to set up the database, and you're done!