[Home](https://bitbucket.org/bandrewfox/exprdb_docs/wiki/Home) | [Expression Sessions](https://bitbucket.org/bandrewfox/exprdb_docs/wiki/SessionExpression)

Contents:

[TOC]

# Edit Core Rows of Series Info

The most important series metadata information can be edited in one form, accessed via the "Edit Series Info or Sample Annotations" link from the wizard page, and then by clicking the following link:

![image10b.png](/images/3572152889-image10b.png)

After that, the page will show all the different core pieces of metadata to edit. All changes to these values will be recorded in a "series_info.rowedit_commands.csv" file so that you can see the exact changes made.

![image31.png](/images/39677058-image31.png)

# Edit other rows of Series Info

There are a few other rows that you may want to edit, and you can do that via this interface where you choose the row you want to edit in the left dropdown, and then in the right dropdown you choose the type of edit that you would like to do. For the series_info.csv file, it usually makes sense to pick "edit the first field" which is the "value" column.

![edit-series-info.png](/images/1339050061-edit-series-info.png)

# Save changes to app

If you are preparing the dataset for the initial database load, then proceed through the [other steps as planned](https://bitbucket.org/bandrewfox/exprdb_docs/wiki/SessionExpression). However, if you have already loaded the data, and you are coming back to edit this file in order to submit new changes, then you need to go to "Load Data from session into app" on the wizard page and then pick the "update_series_using_session_id_and_sample_ids" link to synchronize the changes you made in the text files in the session and push them into the SQL portion of the app.