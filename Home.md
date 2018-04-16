Welcome to the RhymeFinder wiki!
This was a quick project I started working on when I was on an 11 hour bus to Montreal with nothing to do. For our final assignment in CSC148 we were given a huge list of words (if you try `print word for word in words.txt` your IDE will probably become irresponsible for a while) and I thought it was a good opportunity for me to make a cool app and apply some complex python techniques that I've learned outside of class - such as list comprehension, min/max with lambda keys and generators - whilst searching up my own questions on StackOverflow and the like.
I did this a year ago, but have touched up on some of the variable names and added some comments and other small optimizations.

# The algorithm
It's a really simple algorithm that creates a list of words that matches characters in the original word, going from back to front. For example, for the word "purple", it first matches any word ending with 'e', then from those words it matches those that end in "le" etc until it find words that match "purple" or exhausts the list (examples of the first condition is "China" matches to "Indochina"). It doesn't recognize phonics, so 'morph' and 'barf' would be a false-negative, and 'soul' and 'foul' would be a false-positive.

# Complex python techniques
It's important to remember that one of the core concepts to python is "using significant whitespace" (Wikipedia, 2018). This is by design, as it's supposed to be easier to read than other languages. With this in mind, using these techniques can be self-defeating if used inappropriately. 

## List comprehension
Firstly there's list comprehension. It's pretty straight forward, and is super useful. If you've ever had the need to create a temporary list that you might use once, but had to write loops and different variables just to initialize it, this can simply the whole thing into a single line. However, it does makes error checking much harder, as there might be multiple instructions going on in a single line that your IDE might not be able to define. I use it here:

`index_dic = {-1:[word for word in word_set if word[-1]==wordToRhyme[-1]]}`

`(word for word in word_set if word[-1]==wordToRhyme[-1])` is actually a generator object, but by encapsulating it in square brackets it is turned into a list. If you keep it in generator form, you is still an iterable that can be used for 'for' loops. But lists have a lot of useful methods, so I cast it as a list.

List comprehension has 3 major parts: the temporary variable, the iterable and conditionals. The temporary variable I chose was 'word', and the iterable was word_set. So, `...word in word_set...` ~ iterate through word_set, setting the current word_set value to 'word'. The conditional is afterward, and has no colons - allowing for if and else. I did `...if word[-1]==wordToRhyme[-1]`, for strings word and wordToRhyme. The very first part of the list comprehension is what goes in the list iff the conditional is met, and this can technically be anything. Try lst = [print("hey") for i in range(10) if i<5] and it will print "hey" five times. lst is then [None,.. , None]. It just appends the return value of whatever you put at the start. I did `word...` because I want the word to be part of the list iff the word meets my conditional. You could call a function if you want, but generally if you're not returning something ie you want to use it as a glorified printer, it's bad coding practice and you shouldn't use list comprehension.

## Min/max with lambda keys
Python's inbuilt min and max functions are extremely useful for handling numbers, but you may not want to use the numbers at face value- such as maybe applying a trigonometric function to them, or you might not be dealing with numbers at all, such as wanting to find the shortest string in a list of strings. This can be done by using the key parameter, which takes in a function that you can use to manipulate the data to some numeric form. The prototype is key=lambda \<variableName\>: \<some one line function\>. This function _should_ manipulate <variableName> in some meaningful way, but `min(lst,key=lambda x: "hey again")`, however redundant, is also valid syntax. I did `shortestWord = min(mostMatching, key=lambda x: len(x))`, where mostMatching is a string list. My \<variableName\> was x, and my lambda function turns a string into a number representing it's length, so the function finds the shortest word.

## Generators
When using "help" in python, I saw a lot of keywords that I didn't usually interact with. One I thought was interesting was 'yield', which makes a function into a generator that can be called like an iterator in for loops etc. This does not apply too much to my rhyming function, but I want to prompt 'Type a rhyme...' the first time and 'Type a rhyme AGAIN...' any subsequent times. I can do this with a generator, yielding inputs with the input string prompt I want. I could call it once, go and do some other code, then call it again in the same loop and it would still remember it's place. I used it like this: 

```
def generator(length: int)->None:

    '''prompt user to enter words to rhyme, and call find_rhyming_words on their input'''

    yield find_rhyming_words(input('Type a word to rhyme: '),length)

    while True: 

        yield find_rhyming_words(input('Type a word to rhyme again: '),length)
```
