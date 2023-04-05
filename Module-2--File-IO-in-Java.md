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