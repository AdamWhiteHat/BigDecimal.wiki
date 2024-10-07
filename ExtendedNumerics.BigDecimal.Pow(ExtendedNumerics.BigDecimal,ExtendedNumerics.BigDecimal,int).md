#### [ExtendedNumerics.BigDecimal](index 'index')
### [ExtendedNumerics](ExtendedNumerics 'ExtendedNumerics').[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

## BigDecimal.Pow(BigDecimal, BigDecimal, int) Method

Returns a specified number raised to the specified power.  
Note: This method may be a bit slower than the other Pow overloads. Prefer the other overloads if possible.   
To improve execution speed, set [AlwaysTruncate](ExtendedNumerics.BigDecimal.AlwaysTruncate 'ExtendedNumerics.BigDecimal.AlwaysTruncate') to [true](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/bool')   
and set [Precision](ExtendedNumerics.BigDecimal.Precision 'ExtendedNumerics.BigDecimal.Precision') to only the precision that you need.

```csharp
public static ExtendedNumerics.BigDecimal Pow(ExtendedNumerics.BigDecimal @base, ExtendedNumerics.BigDecimal exponent, int precision);
```
#### Parameters

<a name='ExtendedNumerics.BigDecimal.Pow(ExtendedNumerics.BigDecimal,ExtendedNumerics.BigDecimal,int).base'></a>

`base` [BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

<a name='ExtendedNumerics.BigDecimal.Pow(ExtendedNumerics.BigDecimal,ExtendedNumerics.BigDecimal,int).exponent'></a>

`exponent` [BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

<a name='ExtendedNumerics.BigDecimal.Pow(ExtendedNumerics.BigDecimal,ExtendedNumerics.BigDecimal,int).precision'></a>

`precision` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

#### Returns
[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')