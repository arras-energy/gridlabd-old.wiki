# Module
The following feature(s) are added to the MySQL module.

## Export command
The `export` command supports the following options
* `--graph`: Use this option to enable output of a general graph to the mysql database. Example GLM:
~~~~
export --graph my_database;
~~~~
* `--guid`: Use this option with `--graph` to convert all object id numbers to globally unique identifiers. Example GLM:
~~~~
export --graph --guid my_database;
~~~~
* `--no_transaction`: Use this with `--graph` to output the graph without using a single transaction. Example GLM:
~~~~
export --graph --no_transaction my_database;
~~~~
Note: use of this option can result in a corrupted database if the export command does not complete successfully.

# Classes
The following changes were made to the MySQL classes.

## Player
The player object now support advanced queries. The advanced query must return two columns `t` and `x`, ordered by `t` ascending.  The syntax is
~~~~
object player {
    query "select time_value as t, double_value as x order by t asc";
}
~~~~