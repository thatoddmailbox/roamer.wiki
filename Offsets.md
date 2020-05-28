Referring to a migration by its full ID can be quite cumbersome, especially if you need to switch back and forth between migrations quickly. That's why roamer supports a different way of referring to a migration: by its _offset_.

A migration's offset is determined by its order in the list of migrations. You can view this list by doing `roamer status`. For example:
```
you@computer:~/cool-project$ roamer status
    ID             Description
@1  1590355785     Create users table
@2  1590366560     Add profile picture for users
@3  *1590376271    Add first and last names to users
@4  *1590605318    Add additional fields to users

(* = migration has not been applied)
```

You can see, on the left hand side, the offset corresponding to each migration. The offset is made up of an `@` sign and the index of the migration. The offset and the ID are equivalent: in other words, `roamer go 1590366560` and `roamer go @2` are the same command and will do the same thing. It's just a more convenient way of referring to a migration, and it's allowed in any command that refers to a migration ID.

While it's not shown in the list above, `@0` is _also_ a valid offset, and it means "no migrations at all". For example, `roamer go @0` will undo _every_ migration in your project, and will go back to how it initially was.

# Relative offsets
It's also sometimes useful to use a _relative offset_, which is relative to the last migration that was applied. Relative offsets have the form `@+<offset>` (for migrations _after_ the current one) or `@-<offset>` (for migrations  _before_ the current one).

In the example before, `@2` was the last migration applied. So, doing `roamer go @+1` would apply the third migration (with ID `1590376271`), and then repeating that command would apply the fourth migration (with ID `1590605318`). Similarly, `roamer go @-1` will revert the last migration. So in the example from before, `roamer go @-1` would revert `@2`.