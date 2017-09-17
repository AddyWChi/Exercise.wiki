## Spec
Given an unsorted array which has a number in the majority, find that number.  Here majority applies a number appears more than 50% in the array.

## Thought
If the assumption is the number appears more than 50% of time, I just need to check every other number to find that number.

## C#
        public int? GetNumber(params int[] list)
[params](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/params) 
By using the params keyword, you can specify a method parameter that takes a variable number of arguments.

        Dictionary<int, int> log = new Dictionary<int, int>();
[Dictionary Type](https://msdn.microsoft.com/en-us/library/xfhwa508(v=vs.110).aspx)
The code uses 'ContainsKey(num)' to check if it is a known number that's already tracking.

        var num = list.GroupBy(n => n)
                    .OrderByDescending(s => s.Count())
                    .First().Key;
'list' is the unsorted array.  This will get the number that appears most in the list.

## Project
[FindHighFrequencyNumber](https://github.com/AddyWChi/Exercise/tree/051339f2ce680a28f6e78212bfec294fd2d33867/ConsoleApp/FindHighFrequencyNumber) 
