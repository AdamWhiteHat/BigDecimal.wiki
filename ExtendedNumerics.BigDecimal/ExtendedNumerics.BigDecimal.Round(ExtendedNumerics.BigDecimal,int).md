#### [ExtendedNumerics.BigDecimal](index 'index')
### [ExtendedNumerics](ExtendedNumerics 'ExtendedNumerics').[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

## BigDecimal.Round(BigDecimal, int) Method

Rounds a BigDecimal to the given number of digits to the right of the decimal point.  
Pass a negative precision value to round (zero) digits to the left of the decimal point in a manner that mimics Excel's ROUNDDOWN function.

```csharp
public static ExtendedNumerics.BigDecimal Round(ExtendedNumerics.BigDecimal value, int precision);
```
#### Parameters

<a name='ExtendedNumerics.BigDecimal.Round(ExtendedNumerics.BigDecimal,int).value'></a>

`value` [BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

<a name='ExtendedNumerics.BigDecimal.Round(ExtendedNumerics.BigDecimal,int).precision'></a>

`precision` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

#### Returns
[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')