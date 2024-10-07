#### [ExtendedNumerics.BigDecimal](index 'index')
### [ExtendedNumerics](ExtendedNumerics 'ExtendedNumerics').[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

## BigDecimal.CompareTo(float) Method

Compares the current instance to a single-precision floatinig-point value and returns  
an integer that indicates whether the current instance precedes, follows, or  
occurs in the same position in the sort order as the single-precision floatinig-point value.

```csharp
public int CompareTo(float other);
```
#### Parameters

<a name='ExtendedNumerics.BigDecimal.CompareTo(float).other'></a>

`other` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')

The single-precision floatinig-point value to compare with this instance.

#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
A return value of less than zero means this instance precedes the single-precision floatinig-point value in the sort order.  
A return value of zero means  this instance occurs in the same position in the sort order as the single-precision floatinig-point value.  
A return value of greater than zero means this instance follows the single-precision floatinig-point value in the sort order.