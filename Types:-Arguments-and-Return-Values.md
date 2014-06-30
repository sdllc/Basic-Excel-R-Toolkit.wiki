*Some of this is still subject to change; this reflects what's in the current source/release.*

Calling R functions from Excel, and returning values to Excel, requires some conversion between different type systems.  Generally this is transparent to the user, but there are some special cases which need attention.

### Arguments (Excel -> R) ###

When calling R functions from Excel, values are passed as the type Excel thinks they are.  Usually this means numeric values are Reals, although in some cases these may be Integers.  Excel supports Integer, Real (double), Logical (boolean), and String.

 * Single values

Single value arguments are passed as scalars of the appropriate type

 * Ranges (and Excel Arrays)

If you pass an Excel range as an argument (e.g. `=R.SUM(A1:B2)`) it will be passed to R as a *matrix*.  If all the cells in the range contain numeric values, this will be a Real matrix.  If there are mixed types, including empty cells, it will be passed as a Generic matrix.

If your Excel range has headers, BERT won't automatically recognize this.  If you want to pass in data with row or column headers, your function will need to convert them from the first row/column of the matrix.



