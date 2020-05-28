_Migrations_ are how roamer keeps track of changes to your database. Each migration corresponds to a change you make, although there are no limits on how large a migration can be. A migration might just add a single column to a table, or it could create 7 different tables. It's suggested that each migration correspond to a unique feature&mdash;that way, it's easier to keep track of things.

Migrations actually have two parts: the _up migration_ and the _down migration_. The up migration should be the actual change you're making (for example, adding a new column to a table), while the down migration should be the opposite and reverse whatever change you made (in this case, it would be removing that new column from the table). The down migration acts as the "undo button" to whatever you're doing.

> **Sidenote: Why have down migrations?**
>
> It might seem weird at first to require creating a down migration for everything. Won't running down migrations result in data loss? While this certainly is true, they can be an incredibly useful tool when it comes to quickly reverting a change you've made.
>
> If you accidentally apply an up migration at the wrong time or the wrong place, it's much less stressful to have an undo button just a command away, instead of having to frantically log into the database and make manual changes. Your future self will thank you!
>
> You also don't have to worry about accidental down migrations: roamer will _always_ prompt you before running a down migration, unless you use the `-force` flag.

Migrations also have a unique ID, which roamer uses to keep track of them. By default, roamer uses the current Unix timestamp as a new migration's ID; however, you can actually assign anything you want, as long as it's sequential. This is because roamer will sort your migrations alphabetically in order to determine the order in which they should be run.

They also have a short description, which describes the change being made. Write your description like you would a commit message: succinct and useful.

Migrations will be created in a specific directory (normally `migrations/`, though you can change this if you want), and each migration will have two different files, in the form: `ID_description_without_spaces_down.sql` and `ID_description_without_spaces_up.sql`. These are the down and up parts mentioned before.

You can create a new migration by doing `roamer create "<description goes here>"`, which will create the two files mentioned before.