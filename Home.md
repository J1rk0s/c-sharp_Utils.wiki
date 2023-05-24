# Welcome to the c-sharp_Utils wiki!
Here is an documentation of functions in the utils

## Methods
1. RandomUtils.ReverseString method
    * Reverses input string and returns it
    * It is a extension method and to use it write:
    * ```[name] = [name].ReverseString();```
2. RandomUtils.Input
    * Adds a python like input
    * To use it type:
    * ```[data type] [name] = Input<[Data type]>([prompt txt]);```
3. RandomUtils.Capitalize
    * This one is self explanatory
    * Capitalizes a string
    * This is also an extension method
    * To use it write:
    * ```[name] = [name].Capitalize();```
4. MathUtils.QuadraticEquationDiscriminant
    * This method calculates discriminant from quadratic equation
    * To use it write:
    * ```int [name] = QuadraticEquationDiscriminant([int a], [int b], [int c]);```
5. CollectionUtils.BinarySearch
    * This a binary search algorithm
    * To use it write:
    * ```int [name] = BinarySearch([array a], [name of number to be found in array]);```
6. MathUtils.EuclidAlgo
   * This is a euclid algorithm
7. CollectionUtils.MultiplyAllInArray
    * This one is also self explanatory
    * It is also an extension method
    * It multiplies all numbers an a given array
8. RandomUtils.RegexExpressions
    * This is a struct of some usefull regex expressions
9. RandomUtils.Similar
    * This is an extension method
    * Returns similar strings from inputed text
    * To use:
    * ```string[] [variable name] = [string name].Similar();```
10. CollectionUtils.RemoveDuplicates
    * Extension method
    * Removes duplicates from List or Array
    * To use:
    * ```[list or array name] = [list or array name].RemoveDuplicates();```
11. CollectionUtils.LinearSearchAlgo
    * Performs linear search on given array
    * To use:
    * ```int? [name] = LinearSearchAlgo([array name], [target number]);```
12. RandomUtils.ReverseInt
    * Same as ReverseString but this one reverses ints
    * Extension method
    * To use:
    * ```int [name] = [name of int variable].ReverseInt();```
13. RandomUtils.SpongebobCase
    * Extension method
    * Makes spongebob case
    * Example: input = "Hello"
    * Output: "HeLlO"
    * To use:
    * ```string [name] = SpongebobCase([some string]);```
14. CollectionUtils.MultiplyAllInList
    * Multiplies all values in list
15. CollectionUtils.GetSumPairs
    * Returns sum pairs
    * To use:
    * ```foreach(var [name] in GetSumPairs([int array], [target number])){ // Some code }```
    * Input: array = 1,9,5,4,8,3; target number = 10
    * Output: 1,9; 9,1
16. CollectionUtils.GetSumTripletPairs
    * Same as GetSumPairs but this returns sum of three numbers
    * To use:
    * ```foreach(var [name] in GetSumTripletPairs([int array], [target number])){ // Some code }```
    * Input: array = 1,9,5,4,8,3; target number = 18
    * Output: (1, 9, 8) (1, 8, 9) (9, 1, 8) (9, 5, 4) (9, 4, 5) (9, 8, 1) (5, 9, 4) (5, 5, 8) (5, 4, 9) (5, 8, 5) (4, 9, 5) (4, 5, 9) (8, 1, 9) (8, 9, 1)
17. RandomUtils.RandomCase
    * Randomizes case of given text
    * Extension method 
    * To use:
    * ```string [name] = [string].RandomCase;```
    * Example: Input = "Hello" Output = "HelLo"
18. RandomUtils.RandomString
    * Makes random string of given length
    * To use:
    * ```string [name] = RandomString([length]);```
19. CollectionUtils.ListWithRandomValues
    * Returns list with random values of given type and length
    * To use:
    * ```List<[type]> [name] = ListWithRandomValues<[same type]>([length]);```
20. AiUtils.SigmoidFunction.LogisticFunction
    * Returns calculated sigmoid function
    * ```int [name] = AiUtils.SigmoidFunction.LogisticFunction([double]);```
21. AiUtils.LinRegression.LinearRegression
    * Returns calculated propability from given dataset
    * ```double [name] = AiUtils.LinRegression.LinearRegression([dataset], [value to predict]);```
22. RandomUtils.RadianToDegreess
    * Calculates degrees from radians
    * There is same method but reverse
    * ```double [name] = RandomUtils.RadianToDegrees([radians]);```
23. RandomUtils.CelsiusToFahrenhait
    * Calculates celsius from fahrenhait
    * There is same method for reverse operation
    * ```float [name] = RandomUtils.CelsiusToFahrenhait([celsius]);```
24. RandomUtils.ReverseCase
    * Reverses case of given text
    * ```string [name] = RandomUtils.ReverseCase([text]);```
25. RandomUtils.PatternSearch
    * Returns number of paterns found in given string
    * ```int[] [name] = RandomUtils.PatternSearch([input], [pattern]);```
26. RandomUtils.StringAutoCompleter
    * Completes given text from given list
    * ```string[] [name] = RandomUtils.StringAutoCompleter([words], [word to auto complete]);```
27. RandomUtils.HideInImage
    * Hides given text in image
    * ```HideInImage([path], [text]);```
28. MusicConsole.PianoChords
    * Class of piano notes
    * ```MusicConsole.PianoChords.C4;```
29. MusicConsole.PlaySong
    * Plays song with given chords
    * ```MusicConsole.PlaySong([int array]);```
30. CollectionUtils.FisherYatesShuffleNew
    * Shuffles given list
    * ```[name of list].FisherYatesShuffleNew();```
31. CollectionUtils.SelectionSort
    * Sorts list with selection sort algo
    * ```[name of list].SelectionSort();```
32. MathUtils.LevenshteinDistance
    * returns int array
    * https://en.wikipedia.org/wiki/Levenshtein_distance
    * ```int[] <name> = MathUtils.LevenshteinDistance(<name>,<name2>);```
33. MathUtils.Factorial
    * Simple factorial
    * ```BigInteger <name> = MathUtils.Factorial(<number>);```
34. MathUtils.CombinationNumber
    * calculates combination number
    * ```int <name> = MathUtils.CombinationNumber(<int a>, <int b>);```
35. MathUtils.CollatzConjecture
    * calculates Collatz Conjecture
    * ```(int <iterations, int <highestNumber>) = MathUtils.CollatzConjecture(<starting number>);```
36. MathUtils.FibbonacciSequence
    * calculates fibbonacci sequence
    * ```foreach(int <name> in MathUtils.FibbonacciSequence(<end number>)){ // something };```
37. MathUtils.BinetFormula
    * calculates nth fibbonacci number
    * ```ulong <name> = MathUtils.BinetFormula(<nth number>);```
38. MathUtils.EuclideanDistance
    * calculates euclidian distance
    * ```int <name> = MathUtils.EuclideanDistance(<int x1>, <int x2>, <int y1>, <int y2>);```
39. MathUtils.PropabilityWithCombinationNumber
    * calculates propability with combination number
    * ```double <name> = MathUtils.PropabilityWithCombinationNumber(<int a>, <int b>);```
40. MathUtils.IsPrime
    * checks if given number is prime
    * ```bool <name> = <some number>.IsPrime();```
41. MathUtils.FermatNumber
    * calculates fermat number
    * https://en.wikipedia.org/wiki/Fermat_number
    * ```BigInteger <name> = MathUtils.FermatNumber(<int n>);```
42. CollectionUtils.Array2D_To_Array1D_Index
    * converts 2d index to 1d index
    * ```int <name> = CollectionUtils.Array2D_To_Array1D_Index(<index 1>, <index 2>, <array width>);```
43. AiUtils.UsefullFunctions.StandardDeviation
    * calculates standart deviation
    * ```float <name> = AiUtils.UsefullFunctions.StandardDeviation(<int array>);```
44. AiUtils.UsefullFunctions.Variance
    * calculates variance
    * ```float <name> = AiUtils.UsefullFunctions.Variance(<int array>);```
45. AiUtils.UsefullFunctions.HyperbolicTangent
    * calculates hyperbolic tangent from given number
    * ```double <name> = AiUtils.UsefullFunctions.HyperbolicTangent(<double>);```
46. AiUtils.Regression.LinearRegression
    * calculates linear regression
    * ```double <name> = AiUtils.Regression.LinearRegression(<double array x>, <double array y>, <number to predict y for>);```
47. AiUtils.Regression.PCC
    * calculates paerson correlation coefficient
    * ```double <name> = AiUtils.Regression.PCC(<double array x>, <double array y>);```
48. AiUtils.Regression.YIntercept
    * calculates y intercept
    * ```double <name> = AiUtils.Regression.YIntercept(<double array x>, <double array y>);```
49. AiUtils.Regression.Slope
    * calculates slope
    * ```double <name> = AiUtils.Regression.Slope(<double array x>, <double array y>);```
50. AiUtils.Regression.Sx
    * calculates Sx
    * ```double <name> = AiUtils.Regression.Sx(<double array x>);```
51. AiUtils.Regression.Sy
    * calculates Sy
    * ```double <name> = AiUtils.Regression.Sx(<double array y>);```
52. MathUtils.c
    * speed of sound
53. MathUtils.k
    * BoltzmannConstant
54. MusicConsole.Frequency
    * calculates frequency from wavelength
    * ```float <name> = MusicConsole.Frequency(<wavelength>);```
55. MusicConsole.Wavelength
    * calculates wavelength from frequency
    * ```float <name> = MusicConsole.Frequency(<wavelength>);```
56. CollectionUtils.To1DArray
    * Converts 2d array to 1d array
    * ```<type>[] <name> = CollectionUtils.To1DArray(<2d array>);```
57. AiUtils.UsefullFunctions.Midpoint
    * calculates midpoint from given coordinates
    * ```(float <xM>, float <xY>) = AiUtils.UsefullFunctions.Midpoint(<int x1>, <int x2>, <int y1>, <int y2>);```
58. AiUtils.UsefullFunctions.Median
    * calculates median
    * ```float <name> = AiUtils.UsefullFunctions.Median(<int n>, <int nth>);```
59. AiUtils.UsefullFunctions.Weight_Function
    * calculates weight
    * ```float <name> = AiUtils.UsefullFunctions.Weight_Function(<float W>, <float X>);```
60. AiUtils.UsefullFunctions.Cost_Function
    * calculates cost
    * ```float <name> = AiUtils.UsefullFunctions.Cost_Function(<float array y>);```
61. AiUtils.UsefullFunctions.CostPrime_Function
    * calculates cost
    * ```float <name> = AiUtils.UsefullFunctions.CostPrime_Function(<float yMean>, <float y>);```
62. AiUtils.UsefullFunctions.LeakyRELU_Prime_Function
    * Neuron activation function
    * ```float <name> = AiUtils.UsefullFunctions.LeakyRELU_Prime_Function(<float z>, <float alpha>);```
63. AiUtils.UsefullFunctions.LeakyRELU_Function
    * Neuron activation function
    * ```float <name> = AiUtils.UsefullFunctions.LeakyRELU_Function(<float z>, <float alpha>);```
64. AiUtils.UsefullFunctions.Linear_Function
    * Neuron activation function
    * ```float <name> = AiUtils.UsefullFunctions.Linear_Function(<float z>, <float m>);```
65. AiUtils.UsefullFunctions.ELU_Prime_Function
    * Neuron activation function
    * ```float <name> = AiUtils.UsefullFunctions.ELU_Prime_Function(<float x>, <float alpha>);```
66. AiUtils.UsefullFunctions.ELU_Function
    * Neuron activation function
    * ```float <name> = AiUtils.UsefullFunctions.ELU_Function(<float x>, <float alpha>);```
67. AiUtils.UsefullFunctions.RELU_Prime_Function
    * Neuron activation function
    * ```float <name> = AiUtils.UsefullFunctions.RELU_Prime_Function(<float x>);```
68. AiUtils.UsefullFunctions.RELU_Function
    * Neuron activation function
    * ```float <name> = AiUtils.UsefullFunctions.RELU_Function(<float x>);```
69. MathUtils.Permutation
    * Calculates permutation
    * ```int <name> = MathUtils.Permutation(<int x>, <int k>);```

# TODO
Add documentation for math utils and other updated utils
