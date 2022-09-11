[Home](https://bitbucket.org/bandrewfox/exprdb_docs/wiki/Home) | [Expression Sessions](https://bitbucket.org/bandrewfox/exprdb_docs/wiki/SessionExpression)

Here is a screenshot of the options for dealing with the backup and viewing all the session files:

![file-functions.png](/images/2632135841-file-functions.png)

# Expression file backups

Each of the functions which modify the expression matrix file, takes the expr.txt file as input and then modifies it and saves it under the same filename. But, if it is the *first* modification to the expr.txt file, then before it makes the modification, it will save that input file to a new name called "expr.backup.txt" and you will be able to restore from the backup in case you do something wrong with one of the functions.

Each functions applied creates a log file in the session which can be viewed or downloaded. So, you can look at the time stamps on the log files in order to infer how the expr.txt file was modified. *Future feature: make a clear log of the modifications to the expr.txt file so that it can be reproduced or documented in a more clear way.*

# Copying Expression files

From the File Directory View of the session, the expression matrix file has an action called "copy" which will let you make a copy of the expression matrix with a new name.

## Counts vs log2 and normalized 

Some of the calculation steps require an input expression matrix of integer counts (like making a voom object and saving as an RData file). On the other hand, it is best to load log2 normalized data into the SQL part of the app, since most plots use the SQL interface to grab the data. This means that it is useful to have both a counts file and a log2 normalized (or TMM, etc) version of the expression matrix. Using the copy action is how this can be achieved. Be sure to copy the log2 normalized version back to expr.expr.txt (or GEO.expr.txt) prior to running the initial "Load data" for the dataset session.