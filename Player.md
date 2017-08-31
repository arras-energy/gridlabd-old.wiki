The player object now support advanced queries. The advanced query must return two columns `t` and `x`, ordered by `t` ascending.  The syntax is
~~~~
object player {
    query "select time_value as t, double_value as x order by t asc";
}
~~~~