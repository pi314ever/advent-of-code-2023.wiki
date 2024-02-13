## Summary

This problem tests text parsing through recognizing numbers and parsing the lines relatively efficiently.

### Part 1

This part does not have any major edge cases to consider. For each line, each character can be filtered for digits using the `.isdigit()` method. Then, the number to add is just `10 * digits[0] + digits[-1]`. The edge case where there is only one digit is automatically taken care of since the first digit is the last digit.

### Part 2

In this case where words can spell out numbers, we can still linearly search through the line. However, we need to keep in mind of lines like `oneight`. If we use find and replace, it would result in either `on8` or `1ight`, both of which produce incorrect results. Instead, we need to scan from each character place to see if the letters after spell out the number exactly. A simple pseudocode example for this is as follows:

```python
# For each line, do this
numbers_spelled: dict[str, int] #  speleld number to integer representation, e.g.     "two" -> 2
digits: list[int] # Stores the digits seen
for i in range(len(line)):
    # Try to match characters in
    for num_spelled, num in numbers_spelled.items():
        if line[i:i + len(num_spelled)] == num_spelled:
            digits.append(num)
```

Then, the solution can be found similarly to part 1.
