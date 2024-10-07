#### [ExtendedNumerics.BigDecimal](index 'index')
### [ExtendedNumerics](ExtendedNumerics 'ExtendedNumerics').[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

## BigDecimal.CompareTo(double) Method

Compares the current instance to a double-precision floatinig-point value and returns  
an integer that indicates whether the current instance precedes, follows, or  
occurs in the same position in the sort order as the double-precision floatinig-point value.

```csharp
public int CompareTo(double other);
```
#### Parameters

<a name='ExtendedNumerics.BigDecimal.CompareTo(double).other'></a>

`other` [System.Double](https://docs.microsoft.com/en-us/dotnet/api/System.Double 'System.Double')

The double-precision floatinig-point value to compare with this instance.

#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
A return value of less than zero means this instance precedes the double-precision floatinig-point value in the sort order.  
A return value of zero means  this instance occurs in the same position in the sort order as the double-precision floatinig-point value.  
A return value of greater than zero means this instance follows the double-precision floatinig-point value in the sort order.