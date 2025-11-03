#### [ExtendedNumerics.BigDecimal](ExtendedNumerics.BigDecimal 'ExtendedNumerics.BigDecimal')

## ExtendedNumerics.Helpers Namespace

| Classes | |
| :--- | :--- |
| [BigIntegerHelper](ExtendedNumerics.Helpers.BigIntegerHelper 'ExtendedNumerics.Helpers.BigIntegerHelper') | |
| [BigIntegerHelper.FastFactorial](ExtendedNumerics.Helpers.BigIntegerHelper.FastFactorial 'ExtendedNumerics.Helpers.BigIntegerHelper.FastFactorial') | <br/><br/>Calculates a factorial by the divide and conquer method.<br/>This is faster than repeatedly multiplying the next value by a running product<br/>by not repeatedly multiplying by large values.<br/>Essentially, this multiplies every number in the array with its neighbor,<br/>returning an array half as long of products of two numbers.<br/>We then take that array and multiply each pair of values in the array<br/>with its neighbor, resulting in another array half the length of the previous one, and so on...<br/>This results in many multiplications of small, equally sized operands <br/>and only a few multiplications of larger operands.<br/>In the limit, this is more efficient.<br/><br/>The factorial function is used during the calculation of trigonometric functions to arbitrary precision. |
| [SortingOrder](ExtendedNumerics.Helpers.SortingOrder 'ExtendedNumerics.Helpers.SortingOrder') | |
