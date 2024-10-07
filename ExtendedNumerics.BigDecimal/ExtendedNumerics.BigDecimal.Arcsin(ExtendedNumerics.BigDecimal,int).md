#### [ExtendedNumerics.BigDecimal](index 'index')
### [ExtendedNumerics](ExtendedNumerics 'ExtendedNumerics').[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

## BigDecimal.Arcsin(BigDecimal, int) Method

Arbitrary precision inverse sine function.

```csharp
public static ExtendedNumerics.BigDecimal Arcsin(ExtendedNumerics.BigDecimal radians, int precision);
```
#### Parameters

<a name='ExtendedNumerics.BigDecimal.Arcsin(ExtendedNumerics.BigDecimal,int).radians'></a>

`radians` [BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

An angle, measured in radians, in the domain of -1 < x < 1

<a name='ExtendedNumerics.BigDecimal.Arcsin(ExtendedNumerics.BigDecimal,int).precision'></a>

`precision` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

The desired precision in terms of the number of digits to the right of the decimal.

#### Returns
[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')  
The inverse sine of [radians](ExtendedNumerics.BigDecimal.Arcsin(ExtendedNumerics.BigDecimal,int).md#ExtendedNumerics.BigDecimal.Arcsin(ExtendedNumerics.BigDecimal,int).radians 'ExtendedNumerics.BigDecimal.Arcsin(ExtendedNumerics.BigDecimal, int).radians'), in radians.

#### Exceptions

[System.ArgumentOutOfRangeException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException')  
The domain of Arcsin is -1 < x < 1

[System.ArgumentOutOfRangeException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException')  
Argument [radians](ExtendedNumerics.BigDecimal.Arcsin(ExtendedNumerics.BigDecimal,int).md#ExtendedNumerics.BigDecimal.Arcsin(ExtendedNumerics.BigDecimal,int).radians 'ExtendedNumerics.BigDecimal.Arcsin(ExtendedNumerics.BigDecimal, int).radians') outside the domain of -1 < x < 1.