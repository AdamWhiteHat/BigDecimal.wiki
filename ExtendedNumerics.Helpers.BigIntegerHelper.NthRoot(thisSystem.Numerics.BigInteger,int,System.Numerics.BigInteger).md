#### [ExtendedNumerics.BigDecimal](index 'index')
### [ExtendedNumerics.Helpers](ExtendedNumerics.Helpers 'ExtendedNumerics.Helpers').[BigIntegerHelper](ExtendedNumerics.Helpers.BigIntegerHelper 'ExtendedNumerics.Helpers.BigIntegerHelper')

## BigIntegerHelper.NthRoot(this BigInteger, int, BigInteger) Method

  
Returns the NTHs root of a [System.Numerics.BigInteger](https://docs.microsoft.com/en-us/dotnet/api/System.Numerics.BigInteger 'System.Numerics.BigInteger') with [remainder](ExtendedNumerics.Helpers.BigIntegerHelper.NthRoot(thisSystem.Numerics.BigInteger,int,System.Numerics.BigInteger).md#ExtendedNumerics.Helpers.BigIntegerHelper.NthRoot(thisSystem.Numerics.BigInteger,int,System.Numerics.BigInteger).remainder 'ExtendedNumerics.Helpers.BigIntegerHelper.NthRoot(this System.Numerics.BigInteger, int, System.Numerics.BigInteger).remainder').  
  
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