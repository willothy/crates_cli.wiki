### Show
Usage: `cargo crate show <name>`<br>

###### Args
`<name>`
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
The name of a crate to view.
<br>
***
### Find
Usage: `cargo crate find [OPTIONS] <name>`

###### Args
`<name>`
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
The name (or partial name) of a crate to search for.

###### Options
`-f, --filter`
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Only show packages whose names include the search term.

`-a, --all`
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Show all query results.

`-s, --sort`
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Query sort method - defaults to sorting by recent downloads.

`-m, --max_results <max_results>`
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
Set the maximum results to show. Default 3.

***

`--max_results` and `--all` are mutually exclusive. They are executed before `--filter`. This allows chaining of options, so `cargo crate find -af serde` will show all results of the query for `serde`, and `cargo crate find -fm 3 serde` will only show the first 3 results.