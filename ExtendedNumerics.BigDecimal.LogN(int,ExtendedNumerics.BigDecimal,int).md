#### [ExtendedNumerics.BigDecimal](index 'index')
### [ExtendedNumerics](ExtendedNumerics 'ExtendedNumerics').[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

## BigDecimal.LogN(int, BigDecimal, int) Method

Returns the logarithm of an argument in an arbitrary base.

```csharp
public static ExtendedNumerics.BigDecimal LogN(int @base, ExtendedNumerics.BigDecimal argument, int precision);
```
#### Parameters

<a name='ExtendedNumerics.BigDecimal.LogN(int,ExtendedNumerics.BigDecimal,int).base'></a>

`base` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

The base of the logarithm.

<a name='ExtendedNumerics.BigDecimal.LogN(int,ExtendedNumerics.BigDecimal,int).argument'></a>

`argument` [BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

The argument to take the logarithm of.

<a name='ExtendedNumerics.BigDecimal.LogN(int,ExtendedNumerics.BigDecimal,int).precision'></a>

`precision` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

The desired precision in terms of the number of digits to the right of the decimal.

#### Returns
[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')  
The logarithm of the argument in the specified base.