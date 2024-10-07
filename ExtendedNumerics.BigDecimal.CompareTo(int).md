#### [ExtendedNumerics.BigDecimal](index 'index')
### [ExtendedNumerics](ExtendedNumerics 'ExtendedNumerics').[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

## BigDecimal.CompareTo(int) Method

Compares the current instance to a 32-bit signed integer and returns  
an integer that indicates whether the current instance precedes, follows, or  
occurs in the same position in the sort order as the 32-bit signed integer.

```csharp
public int CompareTo(int other);
```
#### Parameters

<a name='ExtendedNumerics.BigDecimal.CompareTo(int).other'></a>

`other` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

The 32-bit signed integer to compare with this instance.

#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
A return value of less than zero means this instance precedes the 32-bit signed integer in the sort order.  
A return value of zero means  this instance occurs in the same position in the sort order as the 32-bit signed integer.  
A return value of greater than zero means this instance follows the 32-bit signed integer in the sort order.