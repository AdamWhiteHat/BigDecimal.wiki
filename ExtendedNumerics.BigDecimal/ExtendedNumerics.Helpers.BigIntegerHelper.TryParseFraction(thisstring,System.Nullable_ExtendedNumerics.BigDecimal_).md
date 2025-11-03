#### [ExtendedNumerics.BigDecimal](https://github.com/AdamWhiteHat/BigDecimal/wiki/ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')
### [ExtendedNumerics.Helpers](ExtendedNumerics.Helpers 'ExtendedNumerics.Helpers').[BigIntegerHelper](ExtendedNumerics.Helpers.BigIntegerHelper 'ExtendedNumerics.Helpers.BigIntegerHelper')

## BigIntegerHelper.TryParseFraction(this string, Nullable<BigDecimal>) Method

ttempt to parse a fraction from a String.

```csharp
public static bool TryParseFraction(this string numberString, out System.Nullable<ExtendedNumerics.BigDecimal> result);
```
#### Parameters

<a name='ExtendedNumerics.Helpers.BigIntegerHelper.TryParseFraction(thisstring,System.Nullable_ExtendedNumerics.BigDecimal_).numberString'></a>

`numberString` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')

<a name='ExtendedNumerics.Helpers.BigIntegerHelper.TryParseFraction(thisstring,System.Nullable_ExtendedNumerics.BigDecimal_).result'></a>

`result` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')

#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')

#### Exceptions

[System.OverflowException](https://docs.microsoft.com/en-us/dotnet/api/System.OverflowException 'System.OverflowException')  
Uncomment this if you want an exception instead of a Boolean.

### Example
" 1234.45 / 346.456 "