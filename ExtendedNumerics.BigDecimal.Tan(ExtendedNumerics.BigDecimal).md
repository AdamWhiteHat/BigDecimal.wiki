#### [ExtendedNumerics.BigDecimal](index 'index')
### [ExtendedNumerics](ExtendedNumerics 'ExtendedNumerics').[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

## BigDecimal.Tan(BigDecimal) Method

Arbitrary precision tangent function.   
The input must not be π/2 or 3π/2, as the tangent is undefined at that value.

```csharp
public static ExtendedNumerics.BigDecimal Tan(ExtendedNumerics.BigDecimal radians);
```
#### Parameters

<a name='ExtendedNumerics.BigDecimal.Tan(ExtendedNumerics.BigDecimal).radians'></a>

`radians` [BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

An angle, measured in radians.

#### Returns
[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')  
The tangent of [radians](ExtendedNumerics.BigDecimal.Tan(ExtendedNumerics.BigDecimal).md#ExtendedNumerics.BigDecimal.Tan(ExtendedNumerics.BigDecimal).radians 'ExtendedNumerics.BigDecimal.Tan(ExtendedNumerics.BigDecimal).radians'), in radians.