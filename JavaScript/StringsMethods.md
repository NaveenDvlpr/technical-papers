# String methods
#### at()
* Takes integer value(index) as an arguement
* Returns the value at the index as a new string
* Negative value finds the element from the last
* No mutating.
```js
const slogan = "Jai Jawan! Jai Kisan!";
console.log(slogan.at(2)); // i
console.log(slogan.at(-1)); // !
````
#### charAt(index)
* returns a new string consisting of the single UTF-16 code unit at the given index.
* indexes the string as a sequence of utf-16 code units.
* Non-mutating

#### charCodeAt()
* returns an integer between 0 and 65535(utf-16 code)
* it returns the integer code of the character at the index
* indexes the string as a sequence of utf-16 code units.
* Non-mutating
* Doesn't support negative indexing
```js
const slogan = "Jai Jawan! Jai Kisan!";
console.log(slogan.charCodeAt(2)); // i05
console.log(slogan.charCodeAt(slogan.length-1)); // 33
```
#### codePointAt()
* similar to charCodeAt()
* returns a non-negative integer representing the Unicode value.

#### concat()
* adds single or multiple strings to a string
* Non mutating
* retuns the new string formed
```js
const firstName = "Harini";
const lastName = "Akula";

console.log(firstName.concat(lastName));
console.log(firstName.concat("xoxo",lastName, "2003"));
```
#### endsWith()
* finds whether the string ends with a specified string
* returns true or false
* non-mutating

```js
const volunteer = "Harini Akula";
const bannedName = "Akula";

console.log(volunteer.endsWith(bannedName))

const volunteer2 = "Jaskirat Singh";
console.log(volunteer2.endsWith(bannedName))
```

#### includes()
* checks whethere string exists in a string
* returns true or false
* non-mutating

#### indexOf()
* finds the first index of a substring match in a string.
* return -1 on failure
* non-mutating
#### lastIndexOf()
* finds the last index of a substring match in a string.
* return -1 on failure
* non-mutating
```js
const volunteer = "Harini Akula";
const bannedName = "Akula";

console.log(volunteer.indexOf("a"))
console.log(volunteer.lastIndexOf("a"))
```

#### localeCompare()
* returns a number indicating whether the string comes before, or after, or is the same as the given string in sort order.
* Results alphabetical sorting
```js
let fruits = ["Mangoes", "musk", "Acrots", "apples"];
console.log(fruits);
fruits.sort(); // lexicographical
console.log(fruits);
fruits = ["Mangoes", "musk", "Acrots", "apples"];
fruits.sort((fruit1, fruit2) => {
  return fruit1.localeCompare(fruit2);
})

console.log(fruits);
```

#### match()
* Accepts a regular expression input.
* Results the matching string.
```js
const slogan = "Jai Jawan, Jai Kisan";
const regex = /Jai/g;
console.log(slogan.match(regex));
```

#### matchAll()
* Returns an iterator of all strings matching the regex.
```js
const slogan = "Jai Jawan, Jai Kisan";
const regex = /Jai/g;
console.log(...slogan.matchAll(regex));
````

#### normalize()
* returns the unicode Normalized form of the string
* Default normalization form is "NFC"

#### padEnd()
* The padEnd() method pads a given string at the end of the string.
* If the specified length is greater than the string length, we can see padding.
```js
const game = "Granny"
const result = game.padEnd(25, "-");
console.log(game);
console.log(result);

const activity = "I'm doing gardening today---"
const result2 = activity.padEnd(40, "hi");
console.log(result2);
```
#### padStart()
* opposite of padEnd()
```js
const game = "Granny"
const result = game.padStart(9, "hi");
console.log(game);
console.log(result);
\\ hihGranny
```

#### repeat(n)
* returns a repeat of the string for n number of times.
* non-mutating.
* n should be a positive integer
```js
const name = "Naveen";
console.log(name.repeat(3));
console.log(name);
```

#### replace()
* same as match()
* replaces the match(es) found with a replacement string.
```js
const slogan = "Jai Jawan, Jai Kisan";
console.log(slogan.replace(/Jai/g, "Jai Jai"));
```

#### replaceAll()
* global version of replace
```js
const slogan = "Jai Jawan, Jai Kisan";
console.log(slogan.replaceAll("Jai", "Jai Jai"));
```

#### search()
* takes a regex
* outputs the first index matching the regex
* returns -1 on failure
```js
const slogan = "Jai Jawan, Jai Kisan";
console.log(slogan.search(/[m-z]/));
```

#### slice()
* Takes the first index and last index of the substring
* Outputs the substring without modifying the original string
```js
const slogan = "Jai Jawan, Jai Kisan";
console.log(slogan.slice(4,9));
console.log(slogan.slice(4));
console.log(slogan.slice(-1));
console.log(slogan.slice(-5, -1));
```

#### split()
* splits the string to array of strings based on the seperator.
```js
const motive = "eat sleep code";
console.log(motive.split(" "));
console.log(motive.split(""));
console.log(motive.split());
```

#### startsWith()
* opposite of endsWith()

#### substring()
* similar to slice()
* does not support negative indexes

#### toLocaleLowerCase()
* converts to lower case, according to any locale-specific case mappings.
#### toLocaleUpperCase()
* converts to uppper case, according to any locale-specific case mappings.

#### toLowerCase()
* returns lower case string
#### toString()
* converts the provided values to primitive string values.
```js
const motive = new String("eat sleep code");
console.log(motive);
const motive2 = motive.toString();
console.log(motive2);
console.log(motive === motive2 ? true : false);
```
#### toUpperCase()
* returns upper case string

#### trim()
* returns the string removing the whitespace around it.
* only removes whitespaces.
```js
const msg = "    are you there?     ";
console.log(msg.trim());
```

#### trimEnd()
* removes white spaces at the end of the string.
* non-mutating
#### trimStart()
* removes white spaces at the start of the string.
* non-mutating

#### valueOf()
The valueOf() method returns the string value from a String object.
```js
const name = new String("Harika");
console.log(name);
console.log(name.valueOf());

const name2 = "Naveen";
console.log(name2.valueOf());
```


### References
[MDN String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)
