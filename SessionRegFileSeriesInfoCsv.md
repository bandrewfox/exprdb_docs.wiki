[Home](https://bitbucket.org/bandrewfox/exprdb_docs/wiki/Home) | [Expression Sessions](https://bitbucket.org/bandrewfox/exprdb_docs/wiki/SessionExpression) | [Files](https://bitbucket.org/bandrewfox/exprdb_docs/wiki/SessionExprFiles)

# Series info [expr.series_info.csv or GEO.series_info.csv]

This file contains information about the whole dataset, such as name, description, organism, etc. It is a CSV file where the first row is a header and has the column names: "key" and "value." There are some required key/value pairs, such as:

* series_name
* default_group
* organism

There are also some additional keys which are useful and inserted in various places in the app:

* series_descript
* default_color
* default_rotated
* default_width
* default_height
* default_dpi
* expr_units
* analyst
* analyst_comments
* pmid