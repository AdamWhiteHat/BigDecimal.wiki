#### [ExtendedNumerics.BigDecimal](index 'index')
### [ExtendedNumerics](ExtendedNumerics 'ExtendedNumerics').[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

## BigDecimal.Arcsec(BigDecimal, int) Method

Arbitrary precision inverse secant function.

```csharp
public static ExtendedNumerics.BigDecimal Arcsec(ExtendedNumerics.BigDecimal radians, int precision);
```
#### Parameters

<a name='ExtendedNumerics.BigDecimal.Arcsec(ExtendedNumerics.BigDecimal,int).radians'></a>

`radians` [BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

An angle, measured in radians, in the domain of -∞ < x <= -1 ∪ 1 <= x < ∞.

<a name='ExtendedNumerics.BigDecimal.Arcsec(ExtendedNumerics.BigDecimal,int).precision'></a>

`precision` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

The desired precision in terms of the number of digits to the right of the decimal.

#### Returns
[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')  
The inverse secant of [radians](ExtendedNumerics.BigDecimal.Arcsec(ExtendedNumerics.BigDecimal,int).md#ExtendedNumerics.BigDecimal.Arcsec(ExtendedNumerics.BigDecimal,int).radians 'ExtendedNumerics.BigDecimal.Arcsec(ExtendedNumerics.BigDecimal, int).radians'), in radians.

#### Exceptions

[System.ArgumentOutOfRangeException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException')  
Argument [radians](ExtendedNumerics.BigDecimal.Arcsec(ExtendedNumerics.BigDecimal,int).md#ExtendedNumerics.BigDecimal.Arcsec(ExtendedNumerics.BigDecimal,int).radians 'ExtendedNumerics.BigDecimal.Arcsec(ExtendedNumerics.BigDecimal, int).radians') outside the domain of -∞ < x <= -1 ∪ 1 <= x < ∞.