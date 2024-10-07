#### [ExtendedNumerics.BigDecimal](index 'index')
### [ExtendedNumerics](ExtendedNumerics 'ExtendedNumerics').[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

## BigDecimal.Csc(BigDecimal) Method

Arbitrary precision cosecant function.   
The input must not be zero or π, as the cosecant is undefined at that value.

```csharp
public static ExtendedNumerics.BigDecimal Csc(ExtendedNumerics.BigDecimal radians);
```
#### Parameters

<a name='ExtendedNumerics.BigDecimal.Csc(ExtendedNumerics.BigDecimal).radians'></a>

`radians` [BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

An angle, measured in radians, which is not zero, π or a multiple of π.

#### Returns
[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')  
The cosecant of [radians](ExtendedNumerics.BigDecimal.Csc(ExtendedNumerics.BigDecimal).md#ExtendedNumerics.BigDecimal.Csc(ExtendedNumerics.BigDecimal).radians 'ExtendedNumerics.BigDecimal.Csc(ExtendedNumerics.BigDecimal).radians'), in radians.

#### Exceptions

[System.ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentException 'System.ArgumentException')  
Argument [radians](ExtendedNumerics.BigDecimal.Csc(ExtendedNumerics.BigDecimal).md#ExtendedNumerics.BigDecimal.Csc(ExtendedNumerics.BigDecimal).radians 'ExtendedNumerics.BigDecimal.Csc(ExtendedNumerics.BigDecimal).radians') cannot be zero.

[System.ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentException 'System.ArgumentException')  
Argument [radians](ExtendedNumerics.BigDecimal.Csc(ExtendedNumerics.BigDecimal).md#ExtendedNumerics.BigDecimal.Csc(ExtendedNumerics.BigDecimal).radians 'ExtendedNumerics.BigDecimal.Csc(ExtendedNumerics.BigDecimal).radians') cannot be π or a multiple of π.