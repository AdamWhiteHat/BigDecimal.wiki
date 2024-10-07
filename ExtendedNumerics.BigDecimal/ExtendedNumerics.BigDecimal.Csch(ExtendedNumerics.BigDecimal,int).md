#### [ExtendedNumerics.BigDecimal](index 'index')
### [ExtendedNumerics](ExtendedNumerics 'ExtendedNumerics').[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

## BigDecimal.Csch(BigDecimal, int) Method

Arbitrary precision hyperbolic cosecant function.  
The input must not be zero.

```csharp
public static ExtendedNumerics.BigDecimal Csch(ExtendedNumerics.BigDecimal radians, int precision);
```
#### Parameters

<a name='ExtendedNumerics.BigDecimal.Csch(ExtendedNumerics.BigDecimal,int).radians'></a>

`radians` [BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

An angle, measured in radians. [radians](ExtendedNumerics.BigDecimal.Csch(ExtendedNumerics.BigDecimal,int).md#ExtendedNumerics.BigDecimal.Csch(ExtendedNumerics.BigDecimal,int).radians 'ExtendedNumerics.BigDecimal.Csch(ExtendedNumerics.BigDecimal, int).radians') cannot be zero.

<a name='ExtendedNumerics.BigDecimal.Csch(ExtendedNumerics.BigDecimal,int).precision'></a>

`precision` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

The desired precision in terms of the number of digits to the right of the decimal.

#### Returns
[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')  
The hyperbolic cosecant of [radians](ExtendedNumerics.BigDecimal.Csch(ExtendedNumerics.BigDecimal,int).md#ExtendedNumerics.BigDecimal.Csch(ExtendedNumerics.BigDecimal,int).radians 'ExtendedNumerics.BigDecimal.Csch(ExtendedNumerics.BigDecimal, int).radians'), in radians.

#### Exceptions

[System.ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentException 'System.ArgumentException')  
Argument [radians](ExtendedNumerics.BigDecimal.Csch(ExtendedNumerics.BigDecimal,int).md#ExtendedNumerics.BigDecimal.Csch(ExtendedNumerics.BigDecimal,int).radians 'ExtendedNumerics.BigDecimal.Csch(ExtendedNumerics.BigDecimal, int).radians') cannot be zero.