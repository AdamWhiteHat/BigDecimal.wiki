#### [ExtendedNumerics.BigDecimal](https://github.com/AdamWhiteHat/BigDecimal/wiki/ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')
### [ExtendedNumerics.Helpers](https://github.com/AdamWhiteHat/BigDecimal/wiki/ExtendedNumerics.Helpers 'ExtendedNumerics.Helpers').[BigIntegerHelper](https://github.com/AdamWhiteHat/BigDecimal/wiki/ExtendedNumerics.Helpers.BigIntegerHelper 'ExtendedNumerics.Helpers.BigIntegerHelper')

## BigIntegerHelper.NthRoot(this BigInteger, int, BigInteger) Method

  
Returns the NTHs root of a [System.Numerics.BigInteger](https://docs.microsoft.com/en-us/dotnet/api/System.Numerics.BigInteger 'System.Numerics.BigInteger') with remainder.  
  
The root must be greater than or equal to 1 or value must be a positive integer.

```csharp
public static System.Numerics.BigInteger NthRoot(this System.Numerics.BigInteger value, int root, out System.Numerics.BigInteger remainder);
```
#### Parameters

<a name='ExtendedNumerics.Helpers.BigIntegerHelper.NthRoot(thisSystem.Numerics.BigInteger,int,System.Numerics.BigInteger).value'></a>

`value` [System.Numerics.BigInteger](https://docs.microsoft.com/en-us/dotnet/api/System.Numerics.BigInteger 'System.Numerics.BigInteger')

<a name='ExtendedNumerics.Helpers.BigIntegerHelper.NthRoot(thisSystem.Numerics.BigInteger,int,System.Numerics.BigInteger).root'></a>

`root` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

<a name='ExtendedNumerics.Helpers.BigIntegerHelper.NthRoot(thisSystem.Numerics.BigInteger,int,System.Numerics.BigInteger).remainder'></a>

`remainder` [System.Numerics.BigInteger](https://docs.microsoft.com/en-us/dotnet/api/System.Numerics.BigInteger 'System.Numerics.BigInteger')

#### Returns
[System.Numerics.BigInteger](https://docs.microsoft.com/en-us/dotnet/api/System.Numerics.BigInteger 'System.Numerics.BigInteger')

#### Exceptions

[System.ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/System.ArgumentException 'System.ArgumentException')