#### [ExtendedNumerics.BigDecimal](index 'index')
### [ExtendedNumerics](ExtendedNumerics 'ExtendedNumerics').[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

## BigDecimal.Cot(BigDecimal) Method

Arbitrary precision cotangent function.   
The input must not be zero, as the cotangent is undefined at that value.

```csharp
public static ExtendedNumerics.BigDecimal Cot(ExtendedNumerics.BigDecimal radians);
```
#### Parameters

<a name='ExtendedNumerics.BigDecimal.Cot(ExtendedNumerics.BigDecimal).radians'></a>

`radians` [BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

An angle, measured in radians, which is not zero, π or a multiple of π.

#### Returns
[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')  
The cotangent of [radians](ExtendedNumerics.BigDecimal.Cot(ExtendedNumerics.BigDecimal).md#ExtendedNumerics.BigDecimal.Cot(ExtendedNumerics.BigDecimal).radians 'ExtendedNumerics.BigDecimal.Cot(ExtendedNumerics.BigDecimal).radians'), in radians.

#### Exceptions

[System.ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentException 'System.ArgumentException')  
Argument [radians](ExtendedNumerics.BigDecimal.Cot(ExtendedNumerics.BigDecimal).md#ExtendedNumerics.BigDecimal.Cot(ExtendedNumerics.BigDecimal).radians 'ExtendedNumerics.BigDecimal.Cot(ExtendedNumerics.BigDecimal).radians') cannot be zero.

[System.ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentException 'System.ArgumentException')  
Argument [radians](ExtendedNumerics.BigDecimal.Cot(ExtendedNumerics.BigDecimal).md#ExtendedNumerics.BigDecimal.Cot(ExtendedNumerics.BigDecimal).radians 'ExtendedNumerics.BigDecimal.Cot(ExtendedNumerics.BigDecimal).radians') cannot be π or a multiple of π.