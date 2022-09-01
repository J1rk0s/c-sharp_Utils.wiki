# Welcome to the c-sharp_Utils wiki!
Here is an documentation of functions in the utils

## Methods
1. ReverseString method
    * Reverses input string and returns it
    * It is a extension method and to use it write:
    * ```[name] = [name].ReverseString();```
2. Input
    * Adds a python like input
    * To use it type:
    * ```[data type] [name] = Input<[Data type]>([prompt txt]);```
3. Capitalize
    * This one is self explanatory
    * Capitalizes a string
    * This is also an extension method
    * To use it write:
    * ```[name] = [name].Capitalize();```
4. QuadraticEquationDiscriminant
    * This method calculates discriminant from quadratic equation
    * To use it write:
    * ```int [name] = QuadraticEquationDiscriminant([int a], [int b], [int c]);```
5. BinarySearch
    * This a binary search algorithm
    * To use it write:
    * ```int [name] = BinarySearch([array a], [name of number to be found in array]);```
6. EuclidAlgo
   * This is a euclid algorithm
7. MultiplyAllInArray
    * This one is also self explanatory
    * It is also an extension method
    * It multiplies all numbers an a given array
8. RegexExpressions
    * This is a struct of some usefull regex expressions
9. Similar
    * This is an extension method
    * Returns similar strings from inputed text
    * To use:
    * ```string[] [variable name] = [string name].Similar();```
10. RemoveDuplicates
    * Extension method
    * Removes duplicates from List or Array
    * To use:
    * ```[list or array name] = [list or array name].RemoveDuplicates();```
11. LinearSearchAlgo
    * Performs linear search on given array
    * To use:
    * ```int? [name] = LinearSearchAlgo([array name], [target number]);```
12. ReverseInt
    * Same as ReverseString but this one reverses ints
    * Extension method
    * To use:
    * ```int [name] = [name of int variable].ReverseInt();```
13. SpongebobCase
    * Extension method
    * Makes spongebob case
    * Example: input = "Hello"
    * Output: "HeLlO"
    * To use:
    * ```string [name] = SpongebobCase([some string]);```
14. GetAddressOfIntArray
    * Returns IntPtr of given int array
    * To use:
    * ```IntPtr [name] = GetAddressOfIntArray([name of int array]);```
15. GetSumPairs
    * Returns sum pairs
    * To use:
    * ```foreach(var [name] in GetSumPairs([int array], [target number])){ // Some code }```
    * Input: array = 1,9,5,4,8,3; target number = 10
    * Output: 1,9; 9,1
16. GetSumTripletPairs
    * Same as GetSumPairs but this returns sum of three numbers
    * To use:
    * ```foreach(var [name] in GetSumTripletPairs([int array], [target number])){ // Some code }```
    * Input: array = 1,9,5,4,8,3; target number = 18
    * Output: (1, 9, 8) (1, 8, 9) (9, 1, 8) (9, 5, 4) (9, 4, 5) (9, 8, 1) (5, 9, 4) (5, 5, 8) (5, 4, 9) (5, 8, 5) (4, 9, 5) (4, 5, 9) (8, 1, 9) (8, 9, 1)
17. RandomCase
    * Randomizes case of given text
    * Extension method 
    * To use:
    * ```string [name] = [string].RandomCase;```
    * Example: Input = "Hello" Output = "HelLo"
18. RandomString
    * Makes random string of given length
    * To use:
    * ```string [name] = RandomString([length]);```
19. ListWithRandomValues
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

# TODO
Add documentation for math utils and other updated utils
