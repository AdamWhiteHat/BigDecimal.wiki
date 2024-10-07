#### [ExtendedNumerics.BigDecimal](index 'index')
### [ExtendedNumerics](ExtendedNumerics 'ExtendedNumerics').[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

## BigDecimal.Equals(Nullable<BigDecimal>, Nullable<BigDecimal>, int) Method

Determines if two instances of BigDecimal are equal, up to [precision](ExtendedNumerics.BigDecimal.Equals(System.Nullable_ExtendedNumerics.BigDecimal_,System.Nullable_ExtendedNumerics.BigDecimal_,int).md#ExtendedNumerics.BigDecimal.Equals(System.Nullable_ExtendedNumerics.BigDecimal_,System.Nullable_ExtendedNumerics.BigDecimal_,int).precision 'ExtendedNumerics.BigDecimal.Equals(System.Nullable<ExtendedNumerics.BigDecimal>, System.Nullable<ExtendedNumerics.BigDecimal>, int).precision') digits.  
The precise behavior of this method depends on the value of [AlwaysTruncate](ExtendedNumerics.BigDecimal.AlwaysTruncate 'ExtendedNumerics.BigDecimal.AlwaysTruncate').  
If [AlwaysTruncate](ExtendedNumerics.BigDecimal.AlwaysTruncate 'ExtendedNumerics.BigDecimal.AlwaysTruncate') is true, then both arguments will first be rounded to [precision](ExtendedNumerics.BigDecimal.Equals(System.Nullable_ExtendedNumerics.BigDecimal_,System.Nullable_ExtendedNumerics.BigDecimal_,int).md#ExtendedNumerics.BigDecimal.Equals(System.Nullable_ExtendedNumerics.BigDecimal_,System.Nullable_ExtendedNumerics.BigDecimal_,int).precision 'ExtendedNumerics.BigDecimal.Equals(System.Nullable<ExtendedNumerics.BigDecimal>, System.Nullable<ExtendedNumerics.BigDecimal>, int).precision') or [Precision](ExtendedNumerics.BigDecimal.Precision 'ExtendedNumerics.BigDecimal.Precision') decimal places,   
which ever is smaller. Then they will be checked for equivalency.   
If [AlwaysTruncate](ExtendedNumerics.BigDecimal.AlwaysTruncate 'ExtendedNumerics.BigDecimal.AlwaysTruncate') is false, then this method will behave as expected.

```csharp
public static bool Equals(System.Nullable<ExtendedNumerics.BigDecimal> left, System.Nullable<ExtendedNumerics.BigDecimal> right, int precision);
```
#### Parameters

<a name='ExtendedNumerics.BigDecimal.Equals(System.Nullable_ExtendedNumerics.BigDecimal_,System.Nullable_ExtendedNumerics.BigDecimal_,int).left'></a>

`left` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')

<a name='ExtendedNumerics.BigDecimal.Equals(System.Nullable_ExtendedNumerics.BigDecimal_,System.Nullable_ExtendedNumerics.BigDecimal_,int).right'></a>

`right` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')

<a name='ExtendedNumerics.BigDecimal.Equals(System.Nullable_ExtendedNumerics.BigDecimal_,System.Nullable_ExtendedNumerics.BigDecimal_,int).precision'></a>

`precision` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

The number of digits to the right of the decimal place to perform the comparison to.  Any digitx beyond this, will be ignored.   
[Precision](ExtendedNumerics.BigDecimal.Precision 'ExtendedNumerics.BigDecimal.Precision') supercedes this parameter, if [AlwaysTruncate](ExtendedNumerics.BigDecimal.AlwaysTruncate 'ExtendedNumerics.BigDecimal.AlwaysTruncate') is true.   
If [AlwaysTruncate](ExtendedNumerics.BigDecimal.AlwaysTruncate 'ExtendedNumerics.BigDecimal.AlwaysTruncate') is true and [Precision](ExtendedNumerics.BigDecimal.Precision 'ExtendedNumerics.BigDecimal.Precision') is smaller than [precision](ExtendedNumerics.BigDecimal.Equals(System.Nullable_ExtendedNumerics.BigDecimal_,System.Nullable_ExtendedNumerics.BigDecimal_,int).md#ExtendedNumerics.BigDecimal.Equals(System.Nullable_ExtendedNumerics.BigDecimal_,System.Nullable_ExtendedNumerics.BigDecimal_,int).precision 'ExtendedNumerics.BigDecimal.Equals(System.Nullable<ExtendedNumerics.BigDecimal>, System.Nullable<ExtendedNumerics.BigDecimal>, int).precision'), then this parameter is effectively ignored.

#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True if the two numbers are equal, up to [precision](ExtendedNumerics.BigDecimal.Equals(System.Nullable_ExtendedNumerics.BigDecimal_,System.Nullable_ExtendedNumerics.BigDecimal_,int).md#ExtendedNumerics.BigDecimal.Equals(System.Nullable_ExtendedNumerics.BigDecimal_,System.Nullable_ExtendedNumerics.BigDecimal_,int).precision 'ExtendedNumerics.BigDecimal.Equals(System.Nullable<ExtendedNumerics.BigDecimal>, System.Nullable<ExtendedNumerics.BigDecimal>, int).precision').