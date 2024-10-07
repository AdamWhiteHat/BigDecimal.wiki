#### [ExtendedNumerics.BigDecimal](index 'index')
### [ExtendedNumerics](ExtendedNumerics 'ExtendedNumerics').[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

## BigDecimal.TryParse(string, BigDecimal) Method

Tries to convert the string representation of a number to its BigDecimal equivalent, and returns a value that indicates whether the conversion succeeded.

```csharp
public static bool TryParse(string input, out ExtendedNumerics.BigDecimal result);
```
#### Parameters

<a name='ExtendedNumerics.BigDecimal.TryParse(string,ExtendedNumerics.BigDecimal).input'></a>

`input` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

The string representation of a number.

<a name='ExtendedNumerics.BigDecimal.TryParse(string,ExtendedNumerics.BigDecimal).result'></a>

`result` [BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

When this method returns, this out parameter contains the BigDecimal equivalent  
            to the number that is contained in value, or default(BigDecimal) if the conversion fails.  
            The conversion fails if the value parameter is null or is not of the correct format.

#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True if parsing was successful and the out parameter contains the parsed value.  
False if parsing failed and the out parameter contains default(BigDecimal).