* [Basic product query](#basic)
* [All products matching a ProductName pattern](#pattern)
* [All patches applied to a product](#patches)
## <a name="basic"></a>Basic product query
To view all products within the default context (all contexts accessible the user):

```powershell
get-msiproductinfo
```

To view all products that are installed in the machine context (products accessible to all users):

```powershell
get-msiproductinfo -context machine
```
## <a name="pattern"></a>All products matching a ProductName pattern
You can always pipe output from these cmdlets to `where-object`:

```powershell
get-msiproductinfo | where { $_.ProductName -like "**Visual Studio**" -and $_.ProductVersion -gt "10.0" }
```

However, to match a ProductName to a pattern you can use the `-name` parameter:

```powershell
get-msiproductinfo -name "**Visual Studio**" | where { $_.ProductVersion -gt "10.0" }
```
## <a name="patches"></a>All patches applied to a product
You can view all patches installed for all products like so:

```powershell
get-msipatchinfo
```

But if you would like to see all patches installed for a specific product - even superseded patches:

```powershell
get-msiproduct "{93489CA8-6656-33A0-A5AC-E0EDEDB17C3E}" | get-msipatchinfo -context All
```

You can also specify the ProductCode directly to get-msipatchinfo as the first unnamed parameter:

```powershell
get-msipatchinfo "{93489CA8-6656-33A0-A5AC-E0EDEDB17C3E}" -context All
```