#### [ExtendedNumerics.BigDecimal](index 'index')
### [ExtendedNumerics](ExtendedNumerics 'ExtendedNumerics').[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

## BigDecimal.Exp(BigDecimal, int) Method

Calculates e^x to arbitrary precision.

```csharp
public static ExtendedNumerics.BigDecimal Exp(ExtendedNumerics.BigDecimal x, int precision);
```
#### Parameters

<a name='ExtendedNumerics.BigDecimal.Exp(ExtendedNumerics.BigDecimal,int).x'></a>

`x` [BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

The exponent to raise e to the power of.

<a name='ExtendedNumerics.BigDecimal.Exp(ExtendedNumerics.BigDecimal,int).precision'></a>

`precision` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

The desired precision in terms of the number of digits to the right of the decimal.

#### Returns
[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')  
The number [e](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/e 'https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/e') raised to the specified power.