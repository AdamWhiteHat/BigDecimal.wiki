#### [ExtendedNumerics.BigDecimal](index 'index')
### [ExtendedNumerics](ExtendedNumerics 'ExtendedNumerics').[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

## BigDecimal.Tan(BigDecimal, int) Method

Arbitrary precision tangent function.   
The input must not be π/2 or 3π/2, as the tangent is undefined at that value.

```csharp
public static ExtendedNumerics.BigDecimal Tan(ExtendedNumerics.BigDecimal radians, int precision);
```
#### Parameters

<a name='ExtendedNumerics.BigDecimal.Tan(ExtendedNumerics.BigDecimal,int).radians'></a>

`radians` [BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

An angle, measured in radians.

<a name='ExtendedNumerics.BigDecimal.Tan(ExtendedNumerics.BigDecimal,int).precision'></a>

`precision` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

The desired precision in terms of the number of digits to the right of the decimal.

#### Returns
[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')  
The tangent of [radians](ExtendedNumerics.BigDecimal.Tan(ExtendedNumerics.BigDecimal,int).md#ExtendedNumerics.BigDecimal.Tan(ExtendedNumerics.BigDecimal,int).radians 'ExtendedNumerics.BigDecimal.Tan(ExtendedNumerics.BigDecimal, int).radians'), in radians.