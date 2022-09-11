[Home](https://bitbucket.org/bandrewfox/exprdb_docs/wiki/Home) | [Expression Sessions](https://bitbucket.org/bandrewfox/exprdb_docs/wiki/SessionExpression)

# Simple formatting or cleaning of the Expression Matrix 

There are these functions which take a mis-formatted expr.txt file and perform some simple changes to try and get it closer to the desired format.

![expr-formatting.png](/images/2382380531-expr-formatting.png)

In the brackets of each bullet choice, it describes the format requirements of the input file.

## Example
This is an expression file that was provided in GEO and it needs several changes.

1. The first line needs to be removed
2. columns 2-6 need to be removed
3. The [feature names](https://bitbucket.org/bandrewfox/exprdb_docs/wiki/SessionExprFeatureNames) need to be changed to symbols
4. The feature with the highest mean needs to be selected in case any of the feature names are the same. (see link for #3 above).

![expr-needs-reformatting.png](/images/2887638064-expr-needs-reformatting.png)