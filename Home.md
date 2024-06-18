Welcome to the Test wiki!
 ```	public static List<string> SearchAndPrintNumbersAfter(ReadOnlySpan<char> source, ReadOnlySpan<char> target)
	{
		int index = 0;
		var foundIds = new List<string>();
		while (index < source.Length)
		{
			// Find the target span within the source span starting from the current index
			int foundIndex = source.Slice(index).IndexOf(target);
			if (foundIndex != -1)
			{
				// Adjust the foundIndex to be relative to the entire source span
				foundIndex += index;

				// Move the index to the character immediately after the found target span
				index = foundIndex + target.Length;

				// max int length number wise
				var FoundInteger = new Span<char>(new char[10]);
				int intCharacterPosition = 0; 
				// Extract and print numbers following the target span
				while (index < source.Length && char.IsDigit(source[index]))
				{
					FoundInteger[intCharacterPosition] = source[index];
					intCharacterPosition++;
					index++;
				}

				foundIds.Add(new string(FoundInteger.Slice(0, intCharacterPosition))); 
			}
			else
			{
				// If no more occurrences are found, break out of the loop
				break;
			}
		}
		return foundIds;
	}
```