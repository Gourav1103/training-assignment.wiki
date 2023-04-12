
# Serialization and Deserialization in Java
Serialization is a mechanism of converting the state of an object into a byte stream. Deserialization is the reverse process where the byte stream is used to recreate the actual Java object in memory. This mechanism is used to persist the object.

![image](https://user-images.githubusercontent.com/98448110/230011135-10eca781-cfe5-4fa9-a4ad-a3ec2c9976b0.png)

The byte stream created is platform independent. So, the object serialized on one platform can be deserialized on a different platform. To make a Java object serializable we implement the java.io.Serializable interface. The ObjectOutputStream class contains writeObject() method for serializing an Object. 

```java
public final void writeObject(Object obj) throws IOException
```

The ObjectInputStream class contains readObject() method for deserializing an object. 

```java
public final Object readObject() throws IOException,ClassNotFoundException
```



## ObjectInputStream class in Java

The objectinputstream class is mainly used to deserialize the primitive data and objects which are written by using ObjectOutputStream. ObjectInputStream can also be used to pass the objects between hosts by using a SocketStream. The objects which implement Serializable or Externalizable interface can only be read using ObjectInputStream.

### List of ObjectInputStream Methods

<table class="alt">
<tbody><tr>
<th>NO</th>
<th>Method</th>
<th>Description</th>
</tr>
<tr>
<td>1</td>
<td>public int available() throws IOException</td>
<td>The available() method returns the number of bytes that can be read without blocking.</td>
</tr>
<tr>
<td>2</td>
<td>public void close() throws IOException</td>
<td>The close() method closes the input stream. It must be called to release any resource associated with the stream.</td>
</tr>
<tr>
<td>3</td>
<td>public void defaultReadObject() throws IOException, ClassNotFoundException</td>
<td>The default ReadObject() method reads the non-static and non-transient fields of the current class from this stream. i.e one cannot use defaultReadObject() to read the static fields. This may only be called from the readObject method of the class being desterilized. You cannot use defaultReadObject() directly.</td>
</tr>
<tr>
<td>4</td>
<td>public int read() throws IOException</td>
<td>The read() method of java.io.ObjectInputStream reads a byte of data. This method will block if no input is available. i.e., some data should be present to read in inputstream otherwise method will block. The actual number of bytes read or -1 is returned when the end of the stream is reached.</td>
</tr>
<tr>
<td>5</td>
<td>public int read(byte[] buf, int off, int len) throws IOException</td>
<td>The read() method read into an array of bytes. There should be some bytes present to be read otherwise the method will block. This method takes 3 parameters, a byte array buff into which the bytes are stored, starting offset off to start reading, Length of bytes len. </td>
</tr>
<tr>
<td>6</td>
<td>public boolean readBoolean() throws IOException</td>
<td>This method reads a Boolean from the stream. It returns true if the byte is non-zero otherwise false</td>
</tr>
<tr>
<td>7</td>
<td>public byte readByte() throws IOException</td>
<td>The readByte() method reads an 8-bit byte.</td>
</tr>
<tr>
<td>8</td>
<td>public char readChar() throws IOException</td>
<td>The readChar() method reads a 16-bit char.</td>
</tr>
<tr>
<td>9</td>
<td>Public double readDouble() throws IOException</td>
<td></td>
</tr>
<tr>
<td>10</td>
<td>public float readFloat() throws IOException</td>
<td>The readFloat() method reads a 32-bit float.</td>
</tr>
<tr>
<td>11</td>
<td>Public int readInt() throws IOException</td>
<td>The readInt() method reads a 32-bit int.</td>
</tr>
<tr>
<td>12</td>
<td>public long readLong() throws IOException</td>
<td>The readLong() method reads a 64-bit float.</td>
</tr>
<tr>
<td>13</td>
<td>Public short readShort() throws IOException</td>
<td>The readShort() method read 16 bit short.</td>
</tr>
<tr>
<td>14</td>
<td>public String readLine() throws IOException</td>
<td>The readLine() method reads in a line that has been terminated by a \n, \r, \r\n or EOF.</td>
</tr>
<tr>
<td>15</td>
<td>public void readFully(byte[] buf) throws IOException<br>
public void readFully(byte[] buf, int off, int len) throws IOException</td>
<td>The readFully() method of ObjectInputStream class Reads bytes until all the bytes in objectinputstream are read. This method is overloaded as It takes 3 parameters, the buffer into which data is stored, from where to start reading, and how many bytes to read.</td>
</tr>
<tr>
<td>16</td>
<td>public ObjectInputStream.GetField readFields() throws IOException, ClassNotFoundException</td>
<td>The readField() method of ObjectInputStream class reads the persistent fields from the stream and makes them available by name.</td>
</tr>
<tr>
<td>17</td>
<td>public final Object readObject() throws IOException, ClassNotFoundException</td>
<td>The readObject() method of ObjectInputStream class is used to read an object from objectinputstresm.</td>
</tr>
<tr>
<td>18</td>
<td>public String readUTF() throws IOException</td>
<td>The readUTF() method of ObjectInputStream class reads a String in modified UTF-8 format. It returns String.</td>
</tr>
<tr>
<td>19</td>
<td>public int readUnsignedShort() throws IOException</td>
<td>The readUnsignedShort() method of ObjectInputStream class reads an unsigned 16 bit short.</td>
</tr>
<tr>
<td>20</td>
<td>public int readUnsignedByte() throws IOException</td>
<td>The readUnsignedByte() method of ObjectInputStream class reads an unsigned 8-bit byte.</td>
</tr>
<tr>
<td>21</td>
<td>public int skipBytes(int len) throws IOException</td>
<td>The skipBytes() method of ObjectInputStream class skips bytes by the number passed as a parameter.</td>
</tr>
<tr>
<td>22</td>
<td>protected Object readObjectOverride() throws IOException, ClassNotFoundException</td>
<td>The readObjectOverride() method of ObjectInputStream class is called by the trusted subclasses of ObjectOutputStream that constructed ObjectOutputStream using the protected no-arg constructor. The subclass is expected to provide an override method with the modifier "final."</td>
</tr>
<tr>
<td>23</td>
<td>public Object readUnshared() throws IOException, ClassNotFoundException</td>
<td>The readUnshared() method of ObjectInputStream class reads an "unshared" object from the ObjectInputStream. </td>
</tr>
<tr>
<td>24</td>
<td>public void registerValidation(ObjectInputValidation obj, int prio) throws NotActiveException, InvalidObjectException</td>
<td>The registerValidation() method of ObjectInputStream class registers an object to be validated before the graph is returned. </td>
</tr>
<tr>
<td>25</td>
<td>protected boolean enableResolveObject(boolean enable) throws SecurityException</td>
<td>The enableResolveObject () method of ObjectInputStream enables the stream to do replacement of objects read from the stream. When enabled, the resolveObject(java.lang.Object) method is called for every object being deserialized.</td>
</tr>
<tr>
<td>26</td>
<td>protected Class&lt;?&gt; resolveClass(ObjectStreamClass desc) throws IOException, ClassNotFoundException</td>
<td>The resolveClass() method loads the local class equivalent of the specified stream class description. Subclasses may implement this method to allow classes to be fetched from an alternate source.</td>
</tr>
<tr>
<td>27</td>
<td>protected void readStreamHeader() throws IOException, StreamCorruptedException</td>
<td>The readStreamHeader() method of ObjectInputStream is provided to allow subclasses to read and verify their stream headers. It reads and verifies the magic number and version number.</td>
</tr>
</tbody></table>


## ObjectOutputStream class in Java

An ObjectOutputStream writes primitive data types and graphs of Java objects to an OutputStream. The objects can be read (reconstituted) using an ObjectInputStream. Persistent storage of objects can be accomplished by using a file for the stream.  

* Only objects that support the java.io.Serializable interface can be written to streams. The class of each serializable object is encoded including the class name and signature of the class, the values of the object’s fields and arrays, and the closure of any other objects referenced from the initial objects.
* The Java ObjectOutputStream is often used together with a Java ObjectInputStream. The ObjectOutputStream is used to write the Java objects, and the ObjectInputStream is used to read the objects again. 

**Constructors : ** 

* **protected ObjectOutputStream() :** Provide a way for subclasses that are completely reimplementing ObjectOutputStream to not have to allocate private data just used by this implementation of ObjectOutputStream.
* **ObjectOutputStream(OutputStream out) :** Creates an ObjectOutputStream that writes to the specified OutputStream. 

