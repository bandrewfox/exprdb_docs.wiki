# New features added in 2022

## Numeric sample annotations

There are several new features to better work with numeric sample annotations.

### Plotting

The standard boxplot + jitter points page shows the gene expression of every sample in a dataset (series) on the y-axis and then groups the samples according to a categorical sample annotation along the x-axis. There is a drop-down on the left of the page, newly renamed "Point location (x-axis)" which has several options for how to display the points. If you select a numeric sample annotation for the "group by" drop-down then choose "exact" in the "point location" drop-down it will plot each point at its exact x-axis location specified by the sample annotation (this will also remove the box and whiskers). I will try to make the "exact" option get auto-selected in case of a numeric group by selection, but currently it is manual.

### Calculating a Score based on correlation

For differential expression testing and generating the log fold-change and FDR scores, the standard limma model is a two-group comparison. A new feature is to run limma using a numeric factor rather than a categorical one. From the "Perform Calculations" page in the sessions, there is a new link under the "two group calcs" link called "continuous calc." That is where you can run the limma model on either the expr.txt file directly, or on the previously generated voom object. The adjusted P-value from that model will be saved as the FDR and the spearman rho will also be saved and will be loaded into the app when you choose "add new scores" in the "Load data" link of the session wizard page. The pearson correlation is also saved in the text output file in case you want to make scatterplots (found in the "Perform calculations" page).

### Discretize a numeric sample annotation

From the session wizard page, use the "edit series or sample annotations" link, and then the first bullet has a link to edit the columns of the sample annotations called "col_edit." On the next page, choose the column name of the numeric annotations and then in the next drop-down, select "make a new column by splitting numeric data into equal groups." On the following page you can choose how many groups. After that step, the samples.csv is updates so you need to update the database with the new sample annotation (from the session wizard click "Load data from session into app" then "update series using session id and sample ids").

## Dotplots

A common way to view gene expression of many genes in a single cell RNA-seq dataset is to use a dotplot. This will be a grid of circles where each column of circles is for a single gene and each row is for a cluster of aggregated cells. The radius of the circle is the percent of cells in the cluster which have positive expression of the gene and the color is the mean of the expression of the gene across those cells in the cluster. 

To generate this plot with any dataset, include those which are scRNA-seq datasets, you can go to the boxplot and one of the links below the boxplot says "dotplot." On the dotplot page you can add additional genes and you can change how you calculate the size and color of the circles.

### "Summarized" scRNA-seq datasets

The Needle Genomics Gene Atlas has not been fully optimized or tested with large scRNA-seq datasets. It works comfortably well with datasets containing 20k cells, but many datasets are much higher and so I generally down-sample the dataset in order to use all the features. 

However, if your main goal is to allow users to make dotplots, then you can load a special "summarized" expression matrix rather than the full matrix of all genes and all cells. The summarized version also has requirements for the sample annotations. These summarized files are much smaller and faster to load and explore with the app. Additionally, the dotplot will be the default plot for these summarized datasets.

I have some R code available to convert a standard expression matrix to a summarized matrix and the samples.csv file. The code is in dotplot.R which you can get if you generate a dotplot and then show the details, look for a function called "make_summary_files." If you want to see a working example with a bulk RNA-seq data, then look at the demo atlas and view the files in the session named "[GSE107011_Monaco_immune_cells_summarized](https://demo.needlegenomics.com/sessions/view_files?cur_session=37S0PH)"

If you'd rather use seurat's dotplot function to generate the data object, then you need to reshape it to work in the app. Here is the format of the expression matrix (expr.expr.txt) and sample annotation file (expr.samples.csv):

#### expr.expr.txt

If you generate this in R, then the rownames are the gene names. There are two columns for each cell type (cluster), so if you have 13 cell type clusters in your dataset, then there will be 26 columns in this file (plus the rownames). For each cluster, one of the summary columns has numeric values representing the mean expression of the gene in that cluster and another column will have the percent of cells which are positive (0.0 - 100.0). You can name your columns however you'd like, but they need to be in the exact same order and with the exact same names as the rownames of the expr.samples.csv file. Additionally, it is best practice to only use R allowed names (i.e. check.names() should not make any changes), so no hyphens, don't start with a number, etc.

#### expr.samples.csv

This is very similar to the standard samples.csv file where the rownames are the sample ids (same order as in expr.txt). The key difference is that there is a column called "_summary_" (be sure to use those underscores at the beginning and end), which has either "mean" or "percent_positive" depending on the data in that column of the expr.txt. You also need to have a column, eg. cell_type, which will be used for the grouping in the dotplot. 

#### expr.series_info.csv

Two very important things:

* The default_group in the expr.series_info.csv file has to specify the column name in the expr.samples.cev file which has the main grouping you used to summarize the expression.
* there is a new key called "default_plot_type" and you need to set its value as "dotplot" in order for the default plot to be the dotplot. If you "edit core rows" of the series_info file, then there is now a field called default_plot_type where you can type "dotplot"


## Attaching files to a series

From the session wizard, if you click "View, Edit and Download files" on the right, there is a link at the top called "Upload additional files." From there, one of the choices is "docs" and in that row you can specify the name of the file as you want it displayed in the app -- just replace XYZ.xyz with your filename and extension (be sure to keep the "docs/" part in there). Then click "go" and you can upload a file from your computer. General users will be able to see and download these files from the series details page.

## Viewing boxplots of multiple genes

### Manyplots

Below the boxplot is a new button next to "show this plot for many genes" which opens a little form where you can paste many gene names. When you click "show plots" it will go to a new page and make a new separate boxplot for each of those genes. Those plots will be configured exactly as the plot which is showing when you click "show plots." 

### Facet

Follow the directions in the previous paragraph, but then click "show combined (faceted)" instead in order to get a single plot with the different genes faceted. Note that some plot options are not allowed with facets: add % nonzero labels, use gene or gene set for grouping, or showing random gene values as a group.

## Custom links

If you are the administrator and you would like your users to have extra links available on the molecule page, then you can add the link information in the .env file. The new entry in the .env file has to be a single line which begins with "EXTRA_LINKS=" and then a comma separated string of links after that. In the links, a few variables are recognized in order to tell the app what values to put into the links:

* [NAME] in link will be substituted by name of gene on page
* [GeneID] in link (or other key names from uniprot) will be substituted
* (link name) in parenthesis after the link will be the hyperlinked string

Example:

    EXTRA_LINKS=https://omim.org/search?search=[NAME]&index=geneMap(OMIM search),http://www.ncbi.nlm.nih.gov/gene/[GeneID](Entrez Gene),http://www.ebi.ac.uk/interpro/entry/[InterPro](InterPro)


## Other new features

* PCA: point shapes can be selected with a drop-down
* PCA: gene loadings are saved to a file automatically when a new PCA is calculated. If you have already performed the PCA and want to re-calculate in order to get the gene loadings, then you can either change one of the PCA options, or you can delete the PCA coordinate files from the session.
* programmatic interactions with the app via R: check out this package: https://github.com/bandrewfox/needleutils
* Export .rnk files: In a general way, you can extract columns from session files from the "View, Edit and Download" page of the session. If a file has the "extract_column" link then click that and choose which column you want to extract.

# Sept - Dec 2022

## GEO accession is hyperlinked

If you have a row in your GEO.series_info.csv file which has a key of "geo_accession" with the GSE id as the value, then it will be hyperlinked to GEO on the series details page. Additionally, if you use the Wizard to load a new GEO dataset, then the geo_accession field will be automatically filled.

## Z-scores for gene sets

The default algorithm for using a gene set to calculate a score for plotting is to take the weighted mean (each gene can be assigned a numeric weight which is just 1.0 if unspecified). Now, if you go to the gene set page (from the Settings page) and pick a gene set collection, you can change the algorithm type to be "Z-score."

## Series Permissions and Labels

Previously, you have been able to assign labels to a series and also restrict access to a series using a mix of pages which are part of the app along with some django/DRF admin pages. So, it was a little clunky and confusing. There are now a more consistent and easier to navigate set of pages to assign labels or permissions to a series. To access from the Settings page, click "series permissions" or "series labels."

A label is useful on the main datasets page if you want to filter to a subset of all datasets. Another place where labels are useful is from the Gene Details page, before the table of expression scores, there is a link to the label (called "Dataset collection") which will show a page of plots with the current gene in all of the datasets/series with that label.

Permissions: the key concept here is a "permission set" which has: a name, a list of series which are part of the set, a list of users and a list of user groups. So, any of the users who have been individually included in the permission set, or part of a user group can access all of the series/datasets in the permission set. It is still a little clunky to create a user group, and there is a link on the permission set page to go to the django admin panel to create users and user groups and assign a user to a user group.

## Sample annotation plots

From the series details page there is a link in the "Analysis" section called "Sample annotation plots." Here you can view the distributions of the annotations or plot them against each other.

## P-values on boxplots

There is a textarea on the form on the left where you can add pairs of groups for a Wilcoxon P-value. Each line in the textare is two numbers separated by a hyphen. The numbers refer to the groups in the boxplot. This will not work until I add ggpubr to the docker instance [not done as of nov 28 2022]

## Remove low expressed genes

In the Session Wizard under "Matrix modifications" if you use the "Pick Features" option, you can choose a threshold for removing low expressed features. (If you would rather keep these genes in the expression matrix and just remove them when running limma, let me know and I can add that option instead).


# Aug/Sept 2023

## On the series Details page

* if a value in the key/value pair is a full URL with "http://" or "https://" then it will be hyperlinked and shown above the details button
* If a value is a link to a URL which is a jpeg or png file (can be an external URL or a Needle Url, it just has to end in "jpg/png/jpeg", then it will show the image inline (using html "img src" tag)
* Any session file attachments which are images are shown inline "img src"
* File attachments are visible to non-logged in users, assuming they have permission to view the associated series

## dotplots

* relative size for max value of percent positive
* default color is blue

## P-value changes on boxplot

* Checkbox option to use stars (*, **, *** ) instead of value
* rotation consistency for ordering of pairs
* defaults for default_add_pvals or default_show_pvals_as_stars allowed in series_info.csv
* Kruzkal-Wallis can be added by using "all" instead of or in addition to a hyphenated pair of integers -- but I couldn't get the Kruzkal Wallis label to show up when the plot is rotated
* Added P-value option to annotation plots (only in mode with boxplots in vertical - ie numeric y-axis and categorical x-axis). I didn't add in the option to have p-values as stars since I thought people would do less Pvalue hacking with sample annotations than genes, but let me know if you like the *, **, *** star options.

## Others

* Add a new grouping in _ summary _ dotplots (eg. cell type on y-axis and disease on x-axis). This also works with multiple genes. 
* In the correlation search, added spearman option and a new option for showing pvals as a separate column. I also added the spearman option for the scatterplot so that the value in the plot will match the one in the table.
* Added a "dodge" checkbox option to the boxplot page which will dodge the points and the boxes by the "color by" selection. I tried dodging with a new sample annotation column, but then got weird results if "dodge by" and "color by" were not the same sample annotation.

