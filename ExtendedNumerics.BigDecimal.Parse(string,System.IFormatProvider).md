#### [ExtendedNumerics.BigDecimal](index 'index')
### [ExtendedNumerics](ExtendedNumerics 'ExtendedNumerics').[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

## BigDecimal.Parse(string, IFormatProvider) Method

Converts the string representation of a decimal in a specified culture-specific format to its BigDecimal equivalent.

```csharp
public static ExtendedNumerics.BigDecimal Parse(string input, System.IFormatProvider provider);
```
#### Parameters

<a name='ExtendedNumerics.BigDecimal.Parse(string,System.IFormatProvider).input'></a>

`input` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

A string that contains a number to convert.

<a name='ExtendedNumerics.BigDecimal.Parse(string,System.IFormatProvider).provider'></a>

`provider` [System.IFormatProvider](https://docs.microsoft.com/en-us/dotnet/api/System.IFormatProvider 'System.IFormatProvider')

An object that provides culture-specific formatting information about value.

#### Returns
[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')  
A BigDecimal equivalent of the supplied string representation of a decimal number in the specified culture-specific format,  
or zero if the input string was null, empty or whitespace.