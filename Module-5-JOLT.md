# Jolt
Jolt (JsOn Language for Transform) is a transformation library, written in Java that allows a developer to convert one JSON structure to another. Jolt provides a set of transformation types, each with their own DSL (called specifications), that define the new structure for outgoing JSON data.

## Why Jolt?
JSON is a language independent data format, commonly used for client-server communication especially when it comes to web-services, configuration-files, other data-descriptors, etc. The incoming JSON data simply needs to be formatted or re-labeled for use in another system or repository, such as Hive, HBase, MongoDB or Elasticsearch.

Before Jolt, input JSON had to go through various conversions before getting the JSON output:
Input JSON -> XML -> XSLT/STX -> XML -> JSON Output

After Jolt, only the Jolt specification file (in JSON format) needs to be written and applied to input JSON to get the JSON output.
Input JSON -> spec.json -> JSON Output

## Advantages 

## Disadvantages

## Basic Structure

```
[ 
  { 
    "operation": "", 
    "spec": { 
        
    } 
  } 
] 
```

Where:

**"operations"**: defines the type of transformation that will be applied.

**"spec"**: field where to put the transformation.

## Operations 

There are several types of operation:-
* **shift**
* **default**
* **remove**
* **sort**
* **cardinality**
* **modify-default-beta**
* **modify-overwrite-beta**

### shift operation

It is used to change the structure of JSON 

**Example:**

**Input JSON**

```JSON
{
  "Customer": {
    "name": "Gourav",
    "email": "gr@email.com",
    "address": "Bapat Square, 120",
    "country": "India",
    "number": "xxxx-xxxx-xx"
  }
}
```
**JSON Spec**

```
[
  {
    "operation": "shift",
    "spec": {
      "Customer": {
        "name": "Person.fullname",
        "email": "Person.email",
        "address": "Person.address.street",
        "country": "Person.address.country",
        "number": ["Person.phonenumber", "Person.mobilenumber"]
      }
    }
  }
]
```

**Output JSON**
```JSON
{
  "Person" : {
    "fullname" : "Gourav",
    "email" : "gr@email.com",
    "address" : {
      "street" : "Bapat Square, 120",
      "country" : "India"
    },
    "phonenumber" : "xxxx-xxxx-xx",
    "mobilenumber" : "xxxx-xxxx-xx"
  }
}
```
Through the "." (dot) notation, we are able to define levels in the new JSON that we want to create. 
With `"name":"Person.fullName"` we take the value of the field name and throw it into the field fullName inside of the object Person, and in `"address":"Person.address.street"` we take the value of the field address and throw it into the field street inside of the object address which will also be contained in the object Person.

### default operation

It is used to add new fields or objects in a JSON if they don't already exist.


**Input JSON**

```JSON
{
  "Customer": {
    "name": "Gourav",
    "email": "gr@email.com",
    "address": "Bapat Square, 120",
    "country": "India",
    "number": "xxxx-xxxx-xx"
  }
}
```
**JSON Spec**
```
[
  {
    "operation": "default",
    "spec": {
      "Customer": {
        "dob": "11/02/1999"
      }
    }
  }
]
```
**Output JSON**
```JSON
{
  "Customer" : {
    "name" : "Gourav",
    "email" : "gr@email.com",
    "address" : "Bapat Square, 120",
    "country" : "India",
    "number" : "xxxx-xxxx-xx",
    "dob" : "11/02/1999"
  }
}
}
```

### remove operation

* It used to remove fields or objects from a JSON.

**Input JSON**
```JSON
{
  "Customer": {
    "name": "Gourav",
    "email": "gr@email.com",
    "password": "xyz"
  }
}
```
**JSON Spec**
```
[
  {
    "operation": "remove",
    "spec": {
      "Customer": {
        "password": ""
      }
    }
  }
]
```
The field to be removed must always be assigned to an empty String, otherwise there will be an error in the transformation and it will not occur.

**JSON Output**
```JSON
{
  "Customer" : {
    "name" : "Gourav",
    "email" : "gr@email.com"
  }
}
```


### sort operations

It used to sort fields and objects in a JSON in alphabetical order.

**Input JSON**

```JSON
{
  "Person": {
    "name": "Gourav",
    "email": "gr@email.com",
    "dob": "12/02.2003",
    "city": "Indore",
    "county": "India",
    "City": "Indore"
  }
}
```

**JSON Spec**
```
[
  {
    "operation": "sort"
  }
]
```

For the operation sort, we don't need to define the "spec" object that we always use together with the "operation" field.

**Output JSON**
```JSON
{
  "Person" : {
    "City" : "Indore",
    "city" : "Indore",
    "county" : "India",
    "dob" : "12/02.2003",
    "email" : "gr@email.com",
    "name" : "Gourav"
  }
}
```

### cardinality

* It used to transform simple fields and objects into lists of objects and vice-versa.
* When we transform a list of objects to a simple field or object, only the first element of the list will be considered.

Transform Objects in to List of objects

**Input JSON**

```JSON
{
  "Person": {
    "name": "Gourav",
    "email": "g@gmail.com",
    "dob": "11/01/2001",
    "city": "Indore"
  }
}
```

**JSON Spec**

```
[
  {
    "operation": "cardinality",
    "spec": {
      "Person": "MANY"
    }
  }
]
```

**Output JSON**

```JSON
{
  "Person" : [ {
    "name" : "Gourav",
    "email" : "g@gmail.com",
    "dob" : "11/01/2001",
    "city" : "Indore"
  } ]
}
```

Transform List of object in to object

**Input JSON** 
```JSON
{
  "Person": [
    {
      "name": "Gourav",
      "email": "g@gmail.com",
      "dob": "11/01/2001",
      "city": "Indore"
    },
    {
      "name": "Niharika",
      "email": "niha@gmail.com",
      "dob": "13/02/2001",
      "city": "Indore"
    }
  ]
}
```

**JSON Spec**
```
[
  {
    "operation": "cardinality",
    "spec": {
      "Person": "ONE"
    }
  }
]
```
**Output JSON**
```JSON
{
  "Person" : {
    "name" : "Gourav",
    "email" : "g@gmail.com",
    "dob" : "11/01/2001",
    "city" : "Indore"
  }
}
```











