#### [ExtendedNumerics.BigDecimal](index 'index')
### [ExtendedNumerics](ExtendedNumerics 'ExtendedNumerics').[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

## BigDecimal.Csch(BigDecimal) Method

Arbitrary precision hyperbolic cosecant function.  
The input must not be zero.

```csharp
public static ExtendedNumerics.BigDecimal Csch(ExtendedNumerics.BigDecimal radians);
```
#### Parameters

<a name='ExtendedNumerics.BigDecimal.Csch(ExtendedNumerics.BigDecimal).radians'></a>

`radians` [BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

An angle, measured in radians. [radians](ExtendedNumerics.BigDecimal.Csch(ExtendedNumerics.BigDecimal).md#ExtendedNumerics.BigDecimal.Csch(ExtendedNumerics.BigDecimal).radians 'ExtendedNumerics.BigDecimal.Csch(ExtendedNumerics.BigDecimal).radians') cannot be zero.

#### Returns
[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')  
The hyperbolic cosecant of [radians](ExtendedNumerics.BigDecimal.Csch(ExtendedNumerics.BigDecimal).md#ExtendedNumerics.BigDecimal.Csch(ExtendedNumerics.BigDecimal).radians 'ExtendedNumerics.BigDecimal.Csch(ExtendedNumerics.BigDecimal).radians'), in radians.

#### Exceptions

[System.ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentException 'System.ArgumentException')  
Argument [radians](ExtendedNumerics.BigDecimal.Csch(ExtendedNumerics.BigDecimal).md#ExtendedNumerics.BigDecimal.Csch(ExtendedNumerics.BigDecimal).radians 'ExtendedNumerics.BigDecimal.Csch(ExtendedNumerics.BigDecimal).radians') cannot be zero.