#### [ExtendedNumerics.BigDecimal](index 'index')
### [ExtendedNumerics](ExtendedNumerics 'ExtendedNumerics').[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

## BigDecimal.TryParse(string, IFormatProvider, BigDecimal) Method

Tries to convert the string representation of a number in a specified style and culture-specific format  
to its BigDecimal equivalent and passing the result to the out parameter if successfull.  
Returns a boolean value that indicates whether the conversion was successful.

```csharp
public static bool TryParse(string input, System.IFormatProvider provider, out ExtendedNumerics.BigDecimal result);
```
#### Parameters

<a name='ExtendedNumerics.BigDecimal.TryParse(string,System.IFormatProvider,ExtendedNumerics.BigDecimal).input'></a>

`input` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The string representation of a number.

<a name='ExtendedNumerics.BigDecimal.TryParse(string,System.IFormatProvider,ExtendedNumerics.BigDecimal).provider'></a>

`provider` [System.IFormatProvider](https://docs.microsoft.com/en-us/dotnet/api/System.IFormatProvider 'System.IFormatProvider')

An object that supplies culture-specific formatting information about value.

<a name='ExtendedNumerics.BigDecimal.TryParse(string,System.IFormatProvider,ExtendedNumerics.BigDecimal).result'></a>

`result` [BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

When this method returns, this out parameter contains the BigDecimal equivalent  
            to the number that is contained in value, or default(BigDecimal) if the conversion fails.  
            The conversion fails if the value parameter is null or is not of the correct format.

#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True if parsing was successful and the out parameter contains the parsed value.  
False if parsing failed and the out parameter contains default(BigDecimal).