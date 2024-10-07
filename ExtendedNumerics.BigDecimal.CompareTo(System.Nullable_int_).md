#### [ExtendedNumerics.BigDecimal](index 'index')
### [ExtendedNumerics](ExtendedNumerics 'ExtendedNumerics').[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

## BigDecimal.CompareTo(Nullable<int>) Method

Compares the current instance to a nullable [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32') value and returns  
an integer that indicates whether the current instance precedes, follows, or  
occurs in the same position in the sort order as the nullable [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32') value.

```csharp
public int CompareTo(System.Nullable<int> other);
```
#### Parameters

<a name='ExtendedNumerics.BigDecimal.CompareTo(System.Nullable_int_).other'></a>

`other` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')

The nullable [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32') value to compare with this instance.

#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
A return value of less than zero means this instance precedes the nullable [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32') value in the sort order.  
A return value of zero means  this instance occurs in the same position in the sort order as the nullable [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32') value.  
A return value of greater than zero means this instance follows the nullable [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32') value in the sort order.