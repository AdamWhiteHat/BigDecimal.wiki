#### [ExtendedNumerics.BigDecimal](index 'index')
### [ExtendedNumerics](ExtendedNumerics 'ExtendedNumerics').[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

## BigDecimal.Arcsin(BigDecimal) Method

Arbitrary precision inverse sine function.

```csharp
public static ExtendedNumerics.BigDecimal Arcsin(ExtendedNumerics.BigDecimal radians);
```
#### Parameters

<a name='ExtendedNumerics.BigDecimal.Arcsin(ExtendedNumerics.BigDecimal).radians'></a>

`radians` [BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

An angle, measured in radians, in the domain of -1 < x < 1

#### Returns
[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')  
The inverse sine of [radians](ExtendedNumerics.BigDecimal.Arcsin(ExtendedNumerics.BigDecimal).md#ExtendedNumerics.BigDecimal.Arcsin(ExtendedNumerics.BigDecimal).radians 'ExtendedNumerics.BigDecimal.Arcsin(ExtendedNumerics.BigDecimal).radians'), in radians.

#### Exceptions

[System.ArgumentOutOfRangeException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException')  
Argument [radians](ExtendedNumerics.BigDecimal.Arcsin(ExtendedNumerics.BigDecimal).md#ExtendedNumerics.BigDecimal.Arcsin(ExtendedNumerics.BigDecimal).radians 'ExtendedNumerics.BigDecimal.Arcsin(ExtendedNumerics.BigDecimal).radians') outside the domain of -1 < x < 1.