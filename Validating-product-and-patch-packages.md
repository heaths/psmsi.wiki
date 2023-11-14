The following examples run Internal Consistency Evaluators (ICE) on product packages. In order for the default _darice.cub_ to be used automatically, you must Orca or MsiVal2 installed which are available in the [Windows SDK](http://bit.ly/winkits).
* [Basic validation using default ICEs](#default)
* [Basic validation using custom ICEs](#custom)
* [Validating a product with patches applied](#patch)

## Basic validation using default ICEs<a name="default"></a>
If Orca or MsiVal2 are installed, `test-msiproduct` will automatically find and use it.

```powershell
test-msiproduct product.msi
```

By default this only emits warnings and errors but you can show informational messages using the default `-Verbose` parameter.

```powershell
test-msiproduct product.msi -v
```

Because rich objects are returned, you can filter the objects as you can with any other objects. If you want to avoid even running certain ICEs - like ICE03 which can take a while to run - you can do that with the `-Include` and `-Exclude` parameters.

```powershell
test-msiproduct product -v -include ICE0* -exclude ICE03
```

This would run ICE01 through ICE09 except for ICE03.
## Basic validation using custom ICEs<a name="custom"></a>
You can also use [custom ICEs](http://bit.ly/customices) in addition to or in lieu of the default ICEs.

```powershell
test-msiproduct product.msi -add custom.cub
```

To use only the custom ICEs, pass the `-NoDefault` parameter.

```powershell
test-msiproduct product.msi -add custom.cub -nodefault
```

You can include and exclude custom ICEs just like with default ICEs.
## Validating a product with patches applied<a name="patch"></a>
There's no supported way in the Windows Installer SDK to run ICEs on the changes a patch would make. The applicable transforms have to be applied to a product, so the `test-msiproduct` cmdlet supports that. What special about this cmdlet is that it applies patches in authored sequence order if using Windows Installer 3.0-style patches (i.e. with an `MsiPatchSequence` table in this case).

You can also specify any arbitrary transforms, which are applied in specified order.

```powershell
test-msiproduct product.msi -patch patch2.msp, patch1.msp -transform ja-JP.mst
```

Transforms are applied first, and assuming that _patch2.msp_ sequences after _patch1.msp_ - despite the order you specified - _patch1.msp_ is still applied first.