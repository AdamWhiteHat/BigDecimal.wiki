#### [ExtendedNumerics.BigDecimal](index 'index')
### [ExtendedNumerics](ExtendedNumerics 'ExtendedNumerics').[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

## BigDecimal.Arccos(BigDecimal) Method

Arbitrary precision inverse cosine function.

```csharp
public static ExtendedNumerics.BigDecimal Arccos(ExtendedNumerics.BigDecimal radians);
```
#### Parameters

<a name='ExtendedNumerics.BigDecimal.Arccos(ExtendedNumerics.BigDecimal).radians'></a>

`radians` [BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

An angle, measured in radians, in the domain of -1 < x < 1

#### Returns
[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')  
The inverse cosine of [radians](ExtendedNumerics.BigDecimal.Arccos(ExtendedNumerics.BigDecimal).md#ExtendedNumerics.BigDecimal.Arccos(ExtendedNumerics.BigDecimal).radians 'ExtendedNumerics.BigDecimal.Arccos(ExtendedNumerics.BigDecimal).radians'), in radians.

#### Exceptions

[System.ArgumentOutOfRangeException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException')  
Argument [radians](ExtendedNumerics.BigDecimal.Arccos(ExtendedNumerics.BigDecimal).md#ExtendedNumerics.BigDecimal.Arccos(ExtendedNumerics.BigDecimal).radians 'ExtendedNumerics.BigDecimal.Arccos(ExtendedNumerics.BigDecimal).radians') outside the domain of -1 < x < 1.