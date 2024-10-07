#### [ExtendedNumerics.BigDecimal](index 'index')
### [ExtendedNumerics](ExtendedNumerics 'ExtendedNumerics').[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

## BigDecimal.Equals(Nullable<BigDecimal>, Nullable<BigDecimal>) Method

Determines if two instances of BigDecimal are equal.   
The precise behavior of this method depends on the values of the static members [AlwaysTruncate](ExtendedNumerics.BigDecimal.AlwaysTruncate 'ExtendedNumerics.BigDecimal.AlwaysTruncate') and [AlwaysNormalize](ExtendedNumerics.BigDecimal.AlwaysNormalize 'ExtendedNumerics.BigDecimal.AlwaysNormalize').  
If [AlwaysTruncate](ExtendedNumerics.BigDecimal.AlwaysTruncate 'ExtendedNumerics.BigDecimal.AlwaysTruncate') or [AlwaysNormalize](ExtendedNumerics.BigDecimal.AlwaysNormalize 'ExtendedNumerics.BigDecimal.AlwaysNormalize') is true, then both values are rounded at [Precision](ExtendedNumerics.BigDecimal.Precision 'ExtendedNumerics.BigDecimal.Precision')   
or normalized with [Normalize(BigDecimal)](ExtendedNumerics.BigDecimal.Normalize(ExtendedNumerics.BigDecimal).md 'ExtendedNumerics.BigDecimal.Normalize(ExtendedNumerics.BigDecimal)'), respectively.  
Then their mantissas and exponents are compared.  
If [AlwaysTruncate](ExtendedNumerics.BigDecimal.AlwaysTruncate 'ExtendedNumerics.BigDecimal.AlwaysTruncate') is false, then their mantissas and exponents are compared exactly as they are, to as many digits as is tracked by their instances  
(which may well exceed [Precision](ExtendedNumerics.BigDecimal.Precision 'ExtendedNumerics.BigDecimal.Precision') and will be unlikely to have the same number of digits,  
unless the same number of multiplications and divisionsn were performed on them).  
If [AlwaysTruncate](ExtendedNumerics.BigDecimal.AlwaysTruncate 'ExtendedNumerics.BigDecimal.AlwaysTruncate') is false, it is recommended that you use the overload of [Equals(Nullable&lt;BigDecimal&gt;, Nullable&lt;BigDecimal&gt;, int)](ExtendedNumerics.BigDecimal.Equals(System.Nullable_ExtendedNumerics.BigDecimal_,System.Nullable_ExtendedNumerics.BigDecimal_,int).md 'ExtendedNumerics.BigDecimal.Equals(System.Nullable<ExtendedNumerics.BigDecimal>, System.Nullable<ExtendedNumerics.BigDecimal>, int)') that takes a precision parameter,  
or you round both values off to some the level of precision that you care about first before calling this method.

```csharp
public static bool Equals(System.Nullable<ExtendedNumerics.BigDecimal> left, System.Nullable<ExtendedNumerics.BigDecimal> right);
```
#### Parameters

<a name='ExtendedNumerics.BigDecimal.Equals(System.Nullable_ExtendedNumerics.BigDecimal_,System.Nullable_ExtendedNumerics.BigDecimal_).left'></a>

`left` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')

<a name='ExtendedNumerics.BigDecimal.Equals(System.Nullable_ExtendedNumerics.BigDecimal_,System.Nullable_ExtendedNumerics.BigDecimal_).right'></a>

`right` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')

#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
True if the two numbers are equal.