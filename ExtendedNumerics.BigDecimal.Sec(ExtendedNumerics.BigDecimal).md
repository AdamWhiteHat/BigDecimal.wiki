#### [ExtendedNumerics.BigDecimal](index 'index')
### [ExtendedNumerics](ExtendedNumerics 'ExtendedNumerics').[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

## BigDecimal.Sec(BigDecimal) Method

Arbitrary precision secant function.   
The input must not be (2*n + 1)*π/2 (an odd multiple of π/2), as the secant is undefined at that value.

```csharp
public static ExtendedNumerics.BigDecimal Sec(ExtendedNumerics.BigDecimal radians);
```
#### Parameters

<a name='ExtendedNumerics.BigDecimal.Sec(ExtendedNumerics.BigDecimal).radians'></a>

`radians` [BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

An angle, measured in radians.

#### Returns
[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')  
The secant of [radians](ExtendedNumerics.BigDecimal.Sec(ExtendedNumerics.BigDecimal).md#ExtendedNumerics.BigDecimal.Sec(ExtendedNumerics.BigDecimal).radians 'ExtendedNumerics.BigDecimal.Sec(ExtendedNumerics.BigDecimal).radians'), in radians.