#### [ExtendedNumerics.BigDecimal](index 'index')
### [ExtendedNumerics](ExtendedNumerics 'ExtendedNumerics').[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

## BigDecimal.Arcsec(BigDecimal) Method

Arbitrary precision inverse secant function.

```csharp
public static ExtendedNumerics.BigDecimal Arcsec(ExtendedNumerics.BigDecimal radians);
```
#### Parameters

<a name='ExtendedNumerics.BigDecimal.Arcsec(ExtendedNumerics.BigDecimal).radians'></a>

`radians` [BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

An angle, measured in radians, in the domain of -∞ < x <= -1 ∪ 1 <= x < ∞.

#### Returns
[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')  
The inverse secant of [radians](ExtendedNumerics.BigDecimal.Arcsec(ExtendedNumerics.BigDecimal).md#ExtendedNumerics.BigDecimal.Arcsec(ExtendedNumerics.BigDecimal).radians 'ExtendedNumerics.BigDecimal.Arcsec(ExtendedNumerics.BigDecimal).radians'), in radians.

#### Exceptions

[System.ArgumentOutOfRangeException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException')  
Argument [radians](ExtendedNumerics.BigDecimal.Arcsec(ExtendedNumerics.BigDecimal).md#ExtendedNumerics.BigDecimal.Arcsec(ExtendedNumerics.BigDecimal).radians 'ExtendedNumerics.BigDecimal.Arcsec(ExtendedNumerics.BigDecimal).radians') outside the domain of -∞ < x <= -1 ∪ 1 <= x < ∞.