# Java File Handling

The File class from the java.io package, allows us to work with files.
To use the File class, create an object of the class, and specify the filename or directory name:

**Example:**
 ```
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
```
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
```
File myObj = new File("C:\\Users\\MyName\\filename.txt");
```

## Write Files in Java

FileWriter class together with its write() method to write some text to the file we created in the example above. Note that when you are done writing to the file, you should close it with the close() method:

**Example:**
```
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
```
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
```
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

