#### [ExtendedNumerics.BigDecimal](index 'index')
### [ExtendedNumerics](ExtendedNumerics 'ExtendedNumerics').[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

## BigDecimal.Arccsc(BigDecimal) Method

Arbitrary precision inverse cosecant function.

```csharp
public static ExtendedNumerics.BigDecimal Arccsc(ExtendedNumerics.BigDecimal radians);
```
#### Parameters

<a name='ExtendedNumerics.BigDecimal.Arccsc(ExtendedNumerics.BigDecimal).radians'></a>

`radians` [BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

An angle, measured in radians, in the domain of -∞ < x <= -1 ∪ 1 <= x < ∞.

#### Returns
[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')  
The inverse cosecant of [radians](ExtendedNumerics.BigDecimal.Arccsc(ExtendedNumerics.BigDecimal).md#ExtendedNumerics.BigDecimal.Arccsc(ExtendedNumerics.BigDecimal).radians 'ExtendedNumerics.BigDecimal.Arccsc(ExtendedNumerics.BigDecimal).radians'), in radians.

#### Exceptions

[System.ArgumentOutOfRangeException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentOutOfRangeException 'System.ArgumentOutOfRangeException')  
Argument [radians](ExtendedNumerics.BigDecimal.Arccsc(ExtendedNumerics.BigDecimal).md#ExtendedNumerics.BigDecimal.Arccsc(ExtendedNumerics.BigDecimal).radians 'ExtendedNumerics.BigDecimal.Arccsc(ExtendedNumerics.BigDecimal).radians') outside the domain of -∞ < x <= -1 ∪ 1 <= x < ∞.