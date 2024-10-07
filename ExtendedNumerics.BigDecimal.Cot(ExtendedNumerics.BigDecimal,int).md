#### [ExtendedNumerics.BigDecimal](index 'index')
### [ExtendedNumerics](ExtendedNumerics 'ExtendedNumerics').[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

## BigDecimal.Cot(BigDecimal, int) Method

Arbitrary precision cotangent function.   
The input must not be zero, as the cotangent is undefined at that value.

```csharp
public static ExtendedNumerics.BigDecimal Cot(ExtendedNumerics.BigDecimal radians, int precision);
```
#### Parameters

<a name='ExtendedNumerics.BigDecimal.Cot(ExtendedNumerics.BigDecimal,int).radians'></a>

`radians` [BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

An angle, measured in radians, which is not zero, π or a multiple of π.

<a name='ExtendedNumerics.BigDecimal.Cot(ExtendedNumerics.BigDecimal,int).precision'></a>

`precision` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

The desired precision in terms of the number of digits to the right of the decimal.

#### Returns
[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')  
The cotangent of [radians](ExtendedNumerics.BigDecimal.Cot(ExtendedNumerics.BigDecimal,int).md#ExtendedNumerics.BigDecimal.Cot(ExtendedNumerics.BigDecimal,int).radians 'ExtendedNumerics.BigDecimal.Cot(ExtendedNumerics.BigDecimal, int).radians'), in radians.

#### Exceptions

[System.ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentException 'System.ArgumentException')  
Argument [radians](ExtendedNumerics.BigDecimal.Cot(ExtendedNumerics.BigDecimal,int).md#ExtendedNumerics.BigDecimal.Cot(ExtendedNumerics.BigDecimal,int).radians 'ExtendedNumerics.BigDecimal.Cot(ExtendedNumerics.BigDecimal, int).radians') cannot be zero.

[System.ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentException 'System.ArgumentException')  
Argument [radians](ExtendedNumerics.BigDecimal.Cot(ExtendedNumerics.BigDecimal,int).md#ExtendedNumerics.BigDecimal.Cot(ExtendedNumerics.BigDecimal,int).radians 'ExtendedNumerics.BigDecimal.Cot(ExtendedNumerics.BigDecimal, int).radians') cannot be π or a multiple of π.