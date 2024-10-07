#### [ExtendedNumerics.BigDecimal](index 'index')
### [ExtendedNumerics](ExtendedNumerics 'ExtendedNumerics').[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

## BigDecimal.CompareTo(BigDecimal) Method

Compares the current instance to a second [BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal') and returns  
an integer that indicates whether the current instance precedes, follows, or  
occurs in the same position in the sort order as the other value.

```csharp
public int CompareTo(ExtendedNumerics.BigDecimal other);
```
#### Parameters

<a name='ExtendedNumerics.BigDecimal.CompareTo(ExtendedNumerics.BigDecimal).other'></a>

`other` [BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

The other value to compare with this instance.

#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
A return value of less than zero means this instance precedes the other value in the sort order.  
A return value of zero means  this instance occurs in the same position in the sort order as the other value.  
A return value of greater than zero means this instance follows the other value in the sort order.