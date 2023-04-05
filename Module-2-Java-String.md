# Introduction to String

In Java, string is basically an object that represents sequence of char values. An [array](https://www.javatpoint.com/array-in-java) of characters works same as Java string. For example:

`char[] ch={'j','a','v','a','t','p','o','i','n','t'};  `

`String s=new String(ch);`  

is same as:

`String s="javatpoint";  `

Java String class provides a lot of methods to perform operations on strings such as compare(), concat(), equals(), split(), length(), replace(), compareTo(), intern(), substring() etc.

The java.lang.String class implements Serializable, Comparable and CharSequence interfaces.
 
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



