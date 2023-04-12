# Introduction to String

In Java, string is basically an object that represents sequence of char values. An array of characters works same as Java string. For example:
```java
 char[] ch={'G','o','u','r','v'};  

 String s=new String(ch);  
```
is same as:

```
java String s="Gourav";  
```

Java String class provides a lot of methods to perform operations on strings such as compare(), concat(), equals(), split(), length(), replace(), compareTo(), intern(), substring() etc.

The java.lang.String class implements Serializable, Comparable and CharSequence interfaces.

## String mathods

<html>
<body>
<table class="ws-table-all notranslate" style="margin:0">
  <tbody><tr>
    <th style="width:22%">Method</th>
    <th style="width:62%">Description</th>
    <th style="width:16%">Return Type</th>
  </tr>
  <tr>
    <td>charAt()</td>
    <td>Returns the character at the specified index (position)</td>
    <td>char</td>
  </tr>
  <tr>
    <td>codePointAt()</td>
    <td>Returns the Unicode of the character at the specified index</td>
    <td>int</td>
  </tr>
  <tr>
    <td>codePointBefore()</td>
    <td>Returns the Unicode of the character before the specified index</td>
    <td>int</td>
  </tr>
  <tr>
    <td>codePointCount()</td>
    <td>Returns the number of Unicode values found in a string.</td>
    <td>int</td>
  </tr>
  <tr>
    <td>compareTo()</td>
    <td>Compares two strings lexicographically</td>
    <td>int</td>
  </tr>
  <tr>
    <td>compareToIgnoreCase()</td>
    <td>Compares two strings lexicographically, ignoring case differences</td>
     <td>int</td>
 </tr>
  <tr>
    <td>concat()</td>
    <td>Appends a string to the end of another string</td>
    <td>String</td>
  </tr>
  <tr>
    <td>contains()</td>
    <td>Checks whether a string contains a sequence of characters</td>
    <td>boolean</td>
  </tr>
  <tr>
    <td>contentEquals()</td>
    <td>Checks whether a string contains the exact same sequence of characters 
    of the specified CharSequence or StringBuffer</td>
    <td>boolean</td>
  </tr>
  <tr>
    <td>copyValueOf()</td>
    <td>Returns a String that represents the characters of the character array</td>
     <td>String</td>
 </tr>
  <tr>
    <td>endsWith()</td>
    <td>Checks whether a string ends with the specified character(s)</td>
     <td>boolean</td>
 </tr>
  <tr>
    <td>equals()</td>
    <td>Compares two strings. Returns true if the strings are equal, and false 
    if not</td>
    <td>boolean</td>
  </tr>
  <tr>
    <td>equalsIgnoreCase()</td>
    <td>Compares two strings, ignoring case considerations</td>
     <td>boolean</td>
 </tr>
  <tr>
    <td>format()</td>
    <td>Returns a formatted string using the specified locale, format string, and arguments</td>
     <td>String</td>
 </tr>
  <tr>
    <td>getBytes()</td>
    <td>Encodes this String into a sequence of bytes using the named charset, storing the result into a new byte array</td>
     <td>byte[]</td>
 </tr>
  <tr>
    <td>getChars()</td>
    <td>Copies characters from a string to an array of chars</td>
     <td>void</td>
 </tr>
  <tr>
    <td>hashCode()</td>
    <td>Returns the hash code of a string</td>
      <td>int</td>
</tr>
  <tr>
    <td>indexOf()</td>
   <td>Returns the position of the first found occurrence of specified characters in a string</td>
      <td>int</td>
 </tr>
  <tr>
    <td>intern()</td>
    <td>Returns the canonical representation for the string object</td>
     <td>String</td>
 </tr>
  <tr>
    <td>isEmpty()</td>
   <td>Checks whether a string is empty or not</td>
      <td>boolean</td>
 </tr>
  <tr>
    <td>lastIndexOf()</td>
    <td>Returns the position of the last found occurrence of specified characters in a string</td>
     <td>int</td>
  </tr>
  <tr>
    <td>length()</td>
    <td>Returns the length of a specified string</td>
    <td>int</td>
 </tr>
  <tr>
    <td>matches()</td>
    <td>Searches a string for a match against a regular expression, and returns the matches</td>
    <td>boolean</td>
 </tr>
  <tr>
    <td>offsetByCodePoints()</td>
    <td>Returns the index within this String that is offset from the given index by codePointOffset code points</td>
    <td>int</td>
  </tr>
  <tr>
    <td>regionMatches()</td>
   <td>Tests if two string regions are equal</td>
     <td>boolean</td>
  </tr>
  <tr>
    <td>replace()</td>
    <td>Searches a string for a specified value, and returns a new string where the specified values are replaced</td>
    <td>String</td>
  </tr>
  <tr>
    <td>replaceFirst()</td>
   <td>Replaces the first occurrence of a substring that matches the given regular expression with the given replacement</td>
    <td>String</td>
 </tr>
  <tr>
    <td>replaceAll()</td>
   <td>Replaces each substring of this string that matches the given regular expression with the given replacement</td>
    <td>String</td>
 </tr>
 <tr>
    <td>split()</td>
   <td>Splits a string into an array of substrings</td>
    <td>String[]</td>
 </tr>
  <tr>
    <td>startsWith()</td>
    <td>Checks whether a string starts with specified characters</td>
    <td>boolean</td>
 </tr>
  <tr>
    <td>subSequence()</td>
   <td>Returns a new character sequence that is a subsequence of this sequence</td>
    <td>CharSequence</td>
 </tr>
  <tr>
    <td>substring()</td>
  <td>Returns a new string which is the substring of a specified string</td>
    <td>String</td>
  </tr>
  <tr>
    <td>toCharArray()</td>
    <td>Converts this string to a new character array</td>
    <td>char[]</td>
  </tr>
  <tr>
    <td>toLowerCase()</td>
    <td>Converts a string to lower case letters</td>
     <td>String</td>
 </tr>
  <tr>
    <td>toString()</td>
   <td>Returns the value of a String object</td>
      <td>String</td>
 </tr>
  <tr>
    <td>toUpperCase()</td>
   <td>Converts a string to upper case letters</td>
      <td>String</td>
 </tr>
  <tr>
    <td>trim()</td>
    <td>Removes whitespace from both ends of a string</td>
    <td>String</td>
  </tr>
  <tr>
    <td>valueOf()</td>
    <td>Returns the string representation of the specified value</td>
    <td>String</td>
  </tr>
</tbody>
</table>
</body>
</html>


## CharSequence Interface

The CharSequence interface is used to represent the sequence of characters. String, StringBuffer and StringBuilder classes implement it. It means, we can create strings in Java by using these three classes.

  ![image](https://user-images.githubusercontent.com/98448110/229759545-f1ac3f99-b68f-42e3-9890-1a62daee754f.png)

The Java String is immutable which means it cannot be changed. Whenever we change any string, a new instance is created. For mutable strings, you can use StringBuffer and StringBuilder classes.

## StringBuffer

**StringBuffer Class:** StringBuffer is a peer class of String that provides much of the functionality of strings. The string represents fixed-length, immutable character sequences while StringBuffer represents growable and writable character sequences. StringBuffer may have characters and substrings inserted in the middle or appended to the end. It will automatically grow to make room for such additions and often has more characters preallocated than are actually needed, to allow room for growth. In order to create a string buffer, an object needs to be created, (i.e.), if we wish to create a new string buffer with name str, then:

`  StringBuffer str = new StringBuffer();  `

**Example:** The following is an example which implements the StringBuffer class

```
 public class stringBuffer {
  
    public static void main(String args[])
    {
        // Creating a new StringBuffer
       StringBuffer str = new StringBuffer("Hello");
       str.append(" World!");
       System.out.println(str);
    }
}
```
**Output:**

`Hello World!`


## StringBuilder

**StringBuilder Class:** Similar to StringBuffer, the StringBuilder in Java represents a mutable sequence of characters. Since the String Class in Java creates an immutable sequence of characters, the StringBuilder class provides an alternative to String Class, as it creates a mutable sequence of characters. The function of StringBuilder is very much similar to the StringBuffer class, as both of them provide an alternative to String Class by making a mutable sequence of characters. Similar to StringBuffer, in order to create a new string with the name str, we need to create an object of StringBuilder, (i.e.):

`StringBuilder str = new StringBuilder();` 

**Example:** The following is an example which implements the StringBuilder class.

```
public class StringBuilder {
  
    // Driver code
    public static void main(String args[])
    {
  
        // Creating a new StringBuilder
        StringBuilder str
            = new StringBuilder("Hello");
  
        str.append(" World!");
  
        System.out.println(str);
    }
}
```
**Output:**

`Hello World!`


## Difference Between StringBuffer and StringBuilder
<html>
<body>
<table><thead><tr><th>StringBuffer Class</th><th>StringBuilder Class</th></tr></thead><tbody><tr><td>StringBuffer is present in Java.</td><td>StringBuilder was introduced in Java 5.</td></tr><tr><td>StringBuffer is synchronized. This means that multiple threads cannot call the methods of StringBuffer simultaneously.</td><td>StringBuilder is asynchronized. This means that multiple threads can call the methods of StringBuilder simultaneously.</td></tr><tr><td>Due to synchronization, StringBuffer is called a thread safe class.</td><td>Due to its asynchronous nature, StringBuilder is not a thread safe class.</td></tr><tr><td>Due to synchronization, StringBuffer is lot slower than StringBuilder.</td><td>Since there is no preliminary check for multiple threads, StringBuilder is a lot faster than StringBuffer.</td></tr></tbody></table></body> </html>


## Storage of String in Java

As we know both Stack and Heap space are part of Java Virtual Machine (JVM). But these memory spaces are used for different purposes. Stack space contains specific values that are short-lived whereas Heap space used by Java Runtime to allocate memory to objects and JRE classes. In Java, strings are stored in the heap area. 

**Why Java strings stored in Heap, not in Stack?** 

String is a class and strings in java treated as an object, hence the object of String class will be stored in Heap, not in the stack area. Let’s go deep into the topic. As we all know we can create string object in two ways i.e 

1) By string literal 

2) By using ‘new’ keyword 

String Literal is created by using a double quote. For Example:

String s=”Welcome”; 

Here the JVM checks the String Constant Pool. If the string does not exist then a new string instance is created and placed in the pool if the string exists then it will not create a new object rather it will return the reference to the same instance. The cache which stores these string instances is known as String Constant pool or String Pool. In earlier versions of Java up to JDK 6 String pool was located inside PermGen(Permanent Generation) space. But in JDK 7 it is moved to the main heap area.

**Why did the String pool move from PermGen to normal heap area?**

PermGen space is limited space, the default size is just 64 MB. And it was a problem of creating and storing too many string objects in PermGen space. That’s why the String pool is moved to a larger heap area. To make the java more memory efficient the concept of string literal is used.

By the use of ‘new’ keyword, the JVM will create a new string object in the normal heap area even if the same string object present in the string pool.



