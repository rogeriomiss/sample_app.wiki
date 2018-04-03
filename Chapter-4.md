# Exercises 4.2.2

1. Assign variables city and state to your current city and state of residence. (If residing outside the U.S., substitute the analogous quantities.)
```
>> city = "Candói"
>> state = "Paraná"
```
2. Using interpolation, print (using puts) a string consisting of the city and state separated by a comma and as space, as in “Los Angeles, CA”.
```
>> puts city + ',' + state
```
3. Repeat the previous exercise but with the city and state separated by a tab character.
```
>> puts city + "\t" + state
```
4. What is the result if you replace double quotes with single quotes in the previous exercise?
```
writes the contents of the contained between the quotation marks
```
# Exercises 4.2.3
1. What is the length of the string “racecar”?
```
>> "racecar".length
=> 7
```
2. Confirm using the reverse method that the string in the previous exercise is the same when its letters are reversed.
```
>> "racecar".reverse
=> "racecar"

```
3. Assign the string “racecar” to the variable s. Confirm using the comparison operator == that s and s.reverse are equal.
```
irb(main):017:0> s = "racecar"
=> "racecar"
irb(main):018:0> s == s.reverse
=> true
```
4. What is the result of running the code shown in Listing 4.9? How does it change if you reassign the variable s to the string “onomatopoeia”? Hint: Use up-arrow to retrieve and edit previous commands
```
irb(main):019:0> puts "It's a palindrome!" if s == s.reverse
It's a palindrome!
=> nil
----------------------------
irb(main):020:0> s = "onomatopoeia"
=> "onomatopoeia"
irb(main):021:0> puts "It's a palindrome!" if s == s.reverse
=> nil
```
# Exercises 4.2.4

1. By replacing FILL_IN with the appropriate comparison test shown in Listing 4.10, define a method for testing palindromes. Hint: Use the comparison shown in Listing 4.9.
```
>> def palindrome_tester(s)
>>   if s == s.reverse
>>     puts "It's a palindrome!"
>>   else
>>     puts "It's not a palindrome."
>>   end
>> end

```
2. By running your palindrome tester on “racecar” and “onomatopoeia”, confirm that the first is a palindrome and the second isn’t.
```
made the test with the two string, and proved that "rececar" is palindrome and "onomatopoeia" is not a palindrome.
```
3. By calling the nil? method on palindrome_tester("racecar"), confirm that its return value is nil (i.e., calling nil? on the result of the method should return true). This is because the code in Listing 4.10 prints its responses instead of returning them.
```
irb(main):030:0> palindrome_tester("rececar").nil?
it's not a palindrome.
=> true
```
# Exercises 4.3.1
1. Assign a to be to the result of splitting the string “A man, a plan, a canal, Panama” on comma-space.
```
>> a = ["A man", "a plan", "a canal", "Panama"]
```
2. Assign s to the string resulting from joining a on nothing.
```
>> a.join
```
3. Split s on whitespace and rejoin on nothing. Use the palindrome test from Listing 4.10 to confirm that the resulting string s is not a palindrome by the current definition. Using the downcase method, show that s.downcase is a palindrome.
```

```
4. What is the result of selecting element 7 from the range of letters a through z? What about the same range reversed? Hint: In both cases you will have to convert the range to an array.
```

```