#### [ExtendedNumerics.BigDecimal](index 'index')
### [ExtendedNumerics](ExtendedNumerics 'ExtendedNumerics').[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

## BigDecimal.CompareTo(decimal) Method

Compares the current instance to a [System.Decimal](https://docs.microsoft.com/en-us/dotnet/api/System.Decimal 'System.Decimal') floating point value and returns  
an integer that indicates whether the current instance precedes, follows, or  
occurs in the same position in the sort order as the [System.Decimal](https://docs.microsoft.com/en-us/dotnet/api/System.Decimal 'System.Decimal') value.

```csharp
public int CompareTo(decimal other);
```
#### Parameters

<a name='ExtendedNumerics.BigDecimal.CompareTo(decimal).other'></a>

`other` [System.Decimal](https://docs.microsoft.com/en-us/dotnet/api/System.Decimal 'System.Decimal')

The [System.Decimal](https://docs.microsoft.com/en-us/dotnet/api/System.Decimal 'System.Decimal') value to compare with this instance.

#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
A return value of less than zero means this instance precedes the [System.Decimal](https://docs.microsoft.com/en-us/dotnet/api/System.Decimal 'System.Decimal') value in the sort order.  
A return value of zero means  this instance occurs in the same position in the sort order as the [System.Decimal](https://docs.microsoft.com/en-us/dotnet/api/System.Decimal 'System.Decimal') value.  
A return value of greater than zero means this instance follows the [System.Decimal](https://docs.microsoft.com/en-us/dotnet/api/System.Decimal 'System.Decimal') value in the sort order.