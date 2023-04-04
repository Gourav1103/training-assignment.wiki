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
