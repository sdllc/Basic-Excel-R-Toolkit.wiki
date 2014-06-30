The first step is to write an R function.  You can write functions directly in the R startup file, although for more complex functions it makes sense to use separate files and `source` them into the environment.  You might also maintain code on a remote file or http server, for central management.

For the most part you don't have to worry about argument and return types, they will behave as expected.  There are a few caveats regarding matrices and ranges, though -- see [the page on types] [1].

For this walkthrough, we will use a simple factorization example and write it in the startup file.

1. Writing the Function
-----------------------

In Excel, click the **ADD-INS** tab.  On the BERT menu, select **Home Directory**.  This will open a file browser in the BERT home directory (by default this is in your user directory).

Open the file in your favorite editor.  Here, I'm using [Scite] [2]:  

![Editing source file](https://raw.githubusercontent.com/StructuredDataLLC/Basic-Excel-R-Toolkit/master/images/editing.png)

Note the function takes two arguments, and the second has a default value.  Here is the function if you want to copy and paste:

```R
CHOLESKY <- function( mat, pivot=FALSE ){ chol(mat, pivot) }
```

Then save the file and switch back to Excel.

[1]: https://github.com/StructuredDataLLC/Basic-Excel-R-Toolkit/wiki/Types:-Arguments-and-Return-Values

[2]: http://www.scintilla.org/SciTE.html
