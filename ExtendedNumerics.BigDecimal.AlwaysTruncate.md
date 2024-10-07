#### [ExtendedNumerics.BigDecimal](index 'index')
### [ExtendedNumerics](ExtendedNumerics 'ExtendedNumerics').[BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

## BigDecimal.AlwaysTruncate Property

Specifies whether the significant digits should be truncated to the given precision after each operation.  
Setting this to true will tend to accumulate errors at the precision boundary after several arithmetic operations.  
Therefore, you should prefer using [Round(BigDecimal, int)](ExtendedNumerics.BigDecimal.Round(ExtendedNumerics.BigDecimal,int).md 'ExtendedNumerics.BigDecimal.Round(ExtendedNumerics.BigDecimal, int)') explicitly when you need it instead,   
such st at the end of a series of operations, especially if you are expecting the result to be truncated at the precision length.  
This should generally be left disabled by default.  
This setting may be useful if you are running into memory or performance issues, as could conceivably be brought on by many operations on irrational numbers.

```csharp
public static bool AlwaysTruncate { get; set; }
```

#### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')