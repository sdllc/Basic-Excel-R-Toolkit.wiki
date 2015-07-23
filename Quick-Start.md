Running R code from Excel in 2 steps:
-------------------------------------

 1. Download and install the [latest release] [1].  You don't need to be Administrator and there's no configuration required.

 2. Open an Excel spreadsheet, select a cell and type `=R.sum(1,2)`.  

That's pretty much it -- you are calling R from Excel.  Of course that's not a particularly useful function; read on to add your own functions.

---

Adding R Functions to Excel
--------------------------- 

 1. Click the Excel **ADD-INS** tab, and click **Home Directory**.  This will pop up a directory window showing the BERT install directory.

 2. Open the file "functions.R" in your favorite code editor.  Write a new function:

    ```R
    my.func <- function( a, b ){ a+b }
    ```
    
    and save the file.

 3. On the **ADD-INS** tab, click **Reload Startup File**.  That will update Excel with your new function.

 4. Select a spreadsheet cell and type `=R.my.func( 3, 4 )`.


[1]: https://github.com/StructuredDataLLC/Basic-Excel-R-Toolkit/releases/latest