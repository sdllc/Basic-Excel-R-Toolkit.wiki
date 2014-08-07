BERT can interact with VBA through the standard Excel interfaces.  You can use this to run named R methods, or execute arbitrary R code.

 * Run named R methods

Any function exported from your startup file, which is available in the spreadsheet, can be run using the `Application.Run` syntax.  For example, the method `SUM` in the sample installer takes a variable number of arguments.  You can run this in VBA with 

```
s = Application.Run( "R.SUM", 1, 2, 3 )
```

 * Run arbitrary R code

You can run arbitrary R code via the `BERT.Exec` method.  This takes a string:

```
Sub RunSomeCode()

   r = "plot( sort( rnorm( 100 )))"
   Application.Run "BERT.Exec", r

End Sub
```

You can also call methods with arguments (and return values) using the `BERT.Call` method:

```
Sub RunAMethod()

   Dim v As Variant
   v = Application.Run("BERT.Call", "rbeta", 100, 2, 5)
   ActiveSheet.Range("A1:A100").Value = v

End Sub
```

See a more complicated example: [kmeans.xlsb][1]

[1]: http://bert-toolkit.com/files/kmeans.xlsb


