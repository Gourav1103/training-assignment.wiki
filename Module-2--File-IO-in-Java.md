# Java File Handling

The File class from the java.io package, allows us to work with files.
To use the File class, create an object of the class, and specify the filename or directory name:

**Example:**
 ```java
 import java.io.File;  // Import the File class
 File myObj = new File("filename.txt"); // Specify the filename
 ```

The File class has many useful methods for creating and getting information about files. 

For example:

<html>
<body>
<table class="ws-table-all notranslate">
<tbody>
<tr>
<th style="width:25%">Method</th>
<th style="width:15%">Type</th>
<th style="width:60%">Description</th>
</tr>
<tr>
<td><code class="w3-codespan">canRead()</code></td>
<td>Boolean</td>
<td>Tests whether the file is readable or not</td>
</tr>
<tr>
<td><code class="w3-codespan">canWrite()</code></td>
<td>Boolean</td>
<td>Tests whether the file is writable or not</td>
<!--<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="tryjava.asp?filename=demo_date_localdatetime">Try it &raquo;</a></td>-->
</tr>
<tr>
<td><code class="w3-codespan">createNewFile()</code></td>
<td>Boolean</td>
<td>Creates an empty file</td>
<!--<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="tryjava.asp?filename=demo_date_localdate">Try it &raquo;</a></td>-->
</tr>
<tr>
<td><code class="w3-codespan">delete()</code></td>
<td>Boolean</td>
<td>Deletes a file</td>
<!--<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="tryjava.asp?filename=demo_date_localdatetime">Try it &raquo;</a></td>-->
</tr>
<tr>
<td><code class="w3-codespan">exists()</code></td>
<td>Boolean</td>
<td>Tests whether the file exists</td>
<!--<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="tryjava.asp?filename=demo_date_localdatetime">Try it &raquo;</a></td>-->
</tr>
<tr>
<td><code class="w3-codespan">getName()</code></td>
<td>String</td>
<td>Returns the name of the file</td>
<!--<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="tryjava.asp?filename=demo_date_localdate">Try it &raquo;</a></td>-->
</tr>
<tr>
<td><code class="w3-codespan">getAbsolutePath()</code></td>
<td>String</td>
<td>Returns the absolute pathname of the file</td>
<!--<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="tryjava.asp?filename=demo_date_localdatetime">Try it &raquo;</a></td>-->
</tr>
<tr>
<td><code class="w3-codespan">length()</code></td>
<td>Long</td>
<td>Returns the size of the file in bytes</td>
<!--<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="tryjava.asp?filename=demo_date_localdatetime">Try it &raquo;</a></td>-->
</tr>
<tr>
<td><code class="w3-codespan">list()</code></td>
<td>String[]</td>
<td>Returns an array of the files in the directory</td>
<!--<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="tryjava.asp?filename=demo_date_localdatetime">Try it &raquo;</a></td>-->
</tr>
<tr>
<td><code class="w3-codespan">mkdir()</code></td>
<td>Boolean</td>
<td>Creates a directory</td>
<!--<td><a target="_blank" class="w3-btn btnsmall btnsmall" href="tryjava.asp?filename=demo_date_localdatetime">Try it &raquo;</a></td>-->
</tr>
</tbody>
</table>
</body>
</html>


## Create Files in Java

To create a file in Java, you can use the createNewFile() method. This method returns a boolean value: true if the file was successfully created, and false if the file already exists. Note that the method is enclosed in a try...catch block. This is necessary because it throws an IOException if an error occurs.

Example:
```java
import java.io.File;  // Import the File class
import java.io.IOException;  // Import the IOException class to handle errors
public class CreateFile {
  public static void main(String[] args) {
    try {
      File myObj = new File("filename.txt");
      if (myObj.createNewFile()) {
        System.out.println("File created: " + myObj.getName());
      } else {
        System.out.println("File already exists.");
      }
    } catch (IOException e) {
      System.out.println("An error occurred.");
      e.printStackTrace();
    }
  }
} 
```

**Output:**
```
File created: filename.txt
```

To create a file in a specific directory (requires permission), specify the path of the file and use double backslashes to escape the "\" character (for Windows). On Mac and Linux you can just write the path, like: /Users/name/filename.txt

**Example:**
```java
File myObj = new File("C:\\Users\\MyName\\filename.txt");
```

## Write Files in Java

FileWriter class together with its write() method to write some text to the file we created in the example above. Note that when you are done writing to the file, you should close it with the close() method:

**Example:**
```java
import java.io.FileWriter;   // Import the FileWriter class
import java.io.IOException;  // Import the IOException class to handle errors

public class WriteToFile {
  public static void main(String[] args) {
    try {
      FileWriter myWriter = new FileWriter("filename.txt");
      myWriter.write("Files in Java might be tricky, but it is fun enough!");
      myWriter.close();
      System.out.println("Successfully wrote to the file.");
    } catch (IOException e) {
      System.out.println("An error occurred.");
      e.printStackTrace();
    }
  }
}
```

## Read the Files in Java

we use the Scanner class to read the contents of the text file:

**Example:**
```java
import java.io.File;  // Import the File class
import java.io.FileNotFoundException;  // Import this class to handle errors
import java.util.Scanner; // Import the Scanner class to read text files
public class ReadFile {
  public static void main(String[] args) {
    try {
      File myObj = new File("filename.txt");
      Scanner myReader = new Scanner(myObj);
      while (myReader.hasNextLine()) {
        String data = myReader.nextLine();
        System.out.println(data);
      }
      myReader.close();
    } catch (FileNotFoundException e) {
      System.out.println("An error occurred.");
      e.printStackTrace();
    }
  }
}
```
## Delete the File in Java

To delete a file in Java, use the delete() method:

**Example:**
```java
import java.io.File;  // Import the File class
public class DeleteFile {
  public static void main(String[] args) { 
    File myObj = new File("filename.txt"); 
    if (myObj.delete()) { 
      System.out.println("Deleted the file: " + myObj.getName());
    } else {
      System.out.println("Failed to delete the file.");
    } 
  } 
}
```
**Output:**
```
Deleted the file: filename.txt
```

## FileInputStream class in java
Java FileInputStream class obtains input bytes from a file. It is used for reading byte-oriented data (streams of raw bytes) such as image data, audio, video etc. You can also read character-stream data. But, for reading streams of characters, it is recommended to use FileReader class.

**Java FileInputStream class methods**

<table class="alt">
<tbody><tr>
<th>Method</th>
<th>Description</th>
</tr>
<tr>
<td>int available()</td>
<td>It is used to return the estimated number of bytes that can be read from the input stream.</td>
</tr>
<tr>
<td>int read()</td>
<td>It is used to read the byte of data from the input stream.</td>
</tr>
<tr>
<td>int read(byte[] b)</td>
<td>It is used to read up to <strong>b.length</strong> bytes of data from the input stream.</td>
</tr>
<tr>
<td>int read(byte[] b, int off, int len)</td>
<td>It is used to read up to <strong>len</strong> bytes of data from the input stream.</td>
</tr>
<tr>
<td>long skip(long x)</td>
<td>It is used to skip over and discards x bytes of data from the input stream.</td>
</tr>
<tr>
<td>FileChannel getChannel()</td>
<td>It is used to return the unique FileChannel object associated with the file input stream.</td>
</tr>
<tr>
<td>FileDescriptor getFD()</td>
<td>It is used to return the FileDescriptor object.</td>
</tr>
<tr>
<td>protected void finalize()</td>
<td>It is used to ensure that the close method is call when there is no more reference to the file input stream.</td>
</tr>
<tr>
<td>void close()</td>
<td>It is used to closes the stream.</td>
</tr>
</tbody></table>

## FileOutputStream in Java

Java FileOutputStream is an output stream used for writing data to a file.
If you have to write primitive values into a file, use FileOutputStream class. You can write byte-oriented as well as character-oriented data through FileOutputStream class. But, for character-oriented data, it is preferred to use FileWriter than FileOutputStream.

**FileOutputStream class methods**

<table class="alt">
<tbody><tr>
<th>Method</th>
<th>Description</th>
</tr>
<tr>
<td>protected void finalize()</td>
<td>It is used to clean up the connection with the file output stream.</td>
</tr>
<tr>
<td>void write(byte[] ary)</td>
<td>It is used to write <strong>ary.length</strong> bytes from the byte array to the file output stream.</td>
</tr>
<tr>
<td>void write(byte[] ary, int off, int len)</td>
<td>It is used to write <strong>len</strong> bytes from the byte array starting at offset <strong>off</strong> to the file output stream.</td>
</tr>
<tr>
<td>void write(int b)</td>
<td>It is used to write the specified byte to the file output stream.</td>
</tr>
<tr>
<td>FileChannel getChannel()</td>
<td>It is used to return the file channel object associated with the file output stream.</td>
</tr>
<tr>
<td>FileDescriptor getFD()</td>
<td>It is used to return the file descriptor associated with the stream.</td>
</tr>
<tr>
<td>void close()</td>
<td>It is used to closes the file output stream.</td>
</tr>
</tbody></table>


