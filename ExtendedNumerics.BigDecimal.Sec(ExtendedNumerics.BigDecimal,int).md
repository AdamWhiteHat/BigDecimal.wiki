#### [ExtendedNumerics.BigDecimal](index 'index')
### [ExtendedNumerics](ExtendedNumerics 'ExtendedNumerics').[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

## BigDecimal.Sec(BigDecimal, int) Method

Arbitrary precision secant function.   
The input must not be (2*n + 1)*π/2 (an odd multiple of π/2), as the secant is undefined at that value.

```csharp
public static ExtendedNumerics.BigDecimal Sec(ExtendedNumerics.BigDecimal radians, int precision);
```
#### Parameters

<a name='ExtendedNumerics.BigDecimal.Sec(ExtendedNumerics.BigDecimal,int).radians'></a>

`radians` [BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

An angle, measured in radians.

<a name='ExtendedNumerics.BigDecimal.Sec(ExtendedNumerics.BigDecimal,int).precision'></a>

`precision` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

The desired precision in terms of the number of digits to the right of the decimal.

#### Returns
[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')  
The secant of [radians](ExtendedNumerics.BigDecimal.Sec(ExtendedNumerics.BigDecimal,int).md#ExtendedNumerics.BigDecimal.Sec(ExtendedNumerics.BigDecimal,int).radians 'ExtendedNumerics.BigDecimal.Sec(ExtendedNumerics.BigDecimal, int).radians'), in radians.