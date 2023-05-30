# Jolt
Jolt (JsOn Language for Transform) is a transformation library, written in Java that allows a developer to convert one JSON structure to another. Jolt provides a set of transformation types, each with their own DSL (called specifications), that define the new structure for outgoing JSON data.

## Why Jolt?
JSON is a language independent data format, commonly used for client-server communication especially when it comes to web-services, configuration-files, other data-descriptors, etc. The incoming JSON data simply needs to be formatted or re-labeled for use in another system or repository, such as Hive, HBase, MongoDB or Elasticsearch.

Before Jolt, input JSON had to go through various conversions before getting the JSON output:
Input JSON -> XML -> XSLT/STX -> XML -> JSON Output

After Jolt, only the Jolt specification file (in JSON format) needs to be written and applied to input JSON to get the JSON output.
Input JSON -> spec.json -> JSON Output

## Advantages 
1. **Used Declarative transformation:** JOLT uses a declarative specification language to define the transformation rules. Instead of writing complex procedural code, you provide a set of transformation specifications that describe how the input JSON should be transformed into the desired output JSON. 
2. **Lightweight and Standalone:** JOLT is a lightweight library that can be easily incorporated into your application without introducing heavy dependencies 
3. **Flexibility:** Jolt offers a wide range of transformation operations, including shifting, renaming, removing, adding, and modifying JSON elements.
4. **Modularity and Reusability:** Jolt promotes modularity and reusability by allowing you to define separate transformation units called "transforms" and combine them to create complex transformations.
5. **Easy-to-learn and Used**


## Disadvantages
1. Jolt is not "stream" based, so if we have a very large Json document to transform we need to have enough memory to hold it.
2. The transform process will create and discard a lot of objects, so the garbage collector will have work to do.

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

It is used to rearrange and transform JSON data. It allows you to map fields from the input JSON to different locations in the output JSON, effectively shifting or reorganizing the data.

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
**Transformation**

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
**Transformation**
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
**Transformation**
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

**Transformation**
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

**Transformation**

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

**Transformation**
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

## Wildcards

*  &
*  Asterisk (*) 
*  @
*  Hash (#)
*  $
*  |

**LHS (Left Hand Side)**
Used to reference the left side of the transformation.

**RHS (Right Hand Side)**
Used to reference the right side of the transformation.

That is, all JSON content that is before : (colon) will be our LHS and what is after : (colon) will be our RHS.

### & (ampersand)
* It uses the content of what is declared in the LHS to compose the structure of the output JSON, without the need to make this content explicit in the transformation. 
* This wildcard is based on the navigation made during the transformation.
* It is used in RHS. 
* It is used in Shift operation.

**Input JSON**

``` JSON
{
  "Person": {
    "name": "Gourav",
    "age": "19"
  }
}
```

**Transformation**
```
[
  {
    "operation": "shift",
    "spec": {
      "Person": {
        "name": "Person.&",
        "Age": "Person.&"
      }
    }
  }
]
```

**Output JSON**
```JSON
{
  "Person" : {
    "name" : "Gourav"
  }
}
```

### * (asterisk)
**References all fields and objects in a JSON without having to make their names explicit in the transformation.**
**It is used in LHS**
**It is used in shift, remove, cardinality, modify-default-beta and modify-overwrite-beta operations**

**Input JSON**

```JSON
{
  "Person": {
    "name": "Gourav",
    "age": "19",
    "city": "Indore",
    "country": "India"
  }
}
```
**Transformation**
```
[
  {
    "operation": "shift",
    "spec": {
      "Person": {
        "*": "Person.&",
        "age": "Person.Age"
      }
    }
  }
]
```
**Output JSON**
```JSON
{
  "Person" : {
    "name" : "Gourav",
    "Age" : "19",
    "city" : "Indore",
    "country" : "India"
  }
}
```

In the line "*": "Person. &", we are taking any content that exists in the input JSON and placing it in an object named "Person" keeping the entire structure of whatever that content is. As for the "age" field, we are taking its value and assigning it to a field named "Age" also within the "Person" object.

Using the wildcard * next to & means that for each field that * finds, & will keep its name and value. This combined use of wildcards is very useful as it allows us to manipulate a JSON without the need to know and declare its content.

### @ 
* References the value of a field or object contained in the input JSON, but has different effects depending on its usage.
* It is used in both LHS and RHS based on the operation.
* It is used in shift, modify-default-beta and modify-overwrite-beta operations

**Example for shift operation:(LHS and RHS)**
**Input JSON**
```JSON
 {
  "Product": {
    "price": "20",
    "number": "1234",
    "company": "company A",
    "manufacture": "company B"
  }
}
```
**Tranformation**
```
[
  {
    "operation": "shift",
    "spec": {
      "Product": {
        "@(0,company)": "Product.@(0,manufacture)"
      }
    }
  }
]
```

**Output JSON**
``` JSON
{
  "Product" : {
    "company B" : "company A"
  }
}
```
Example for modify-default-beta operation(RHS):
 
**Input JSON:**
```JSON
{
  "product": {
    "name": "Product A",
    "price": 10,
    "manufacturer": "Company A"
  }
}
```
**Transformation**
```JSON
[
  {
    "operation": "modify-default-beta",
    "spec": {
      "product": {
        "company": "@(1,manufacturer)"
      }
    }
  }
]
```
**Output JSON**
```JSON
{
  "product" : {
    "name" : "Product A",
    "price" : 10,
    "manufacturer" : "Company A",
    "company" : "Company A"
  }
}
```

Example of modify-overwrite-beta:

**Input JSON**
```JSON
{
  "product": {
    "name": "Product A",
    "price": 10,
    "manufacturer": "Company A"
  }
}
```






### $

* References the name of a field or object contained in the input JSON to be used as the value of a field or object in the output JSON.
* It is used in LHS.
* It is used in shift operation.

**Example**
**Input JSON**

```JSON
{
  "Product": {
    "price": "20",
    "number": "1234"
  }
}
```
**Transformation**
```
[
  {
    "operation": "shift",
    "spec": {
      "Product": {
        "*": {
          "$": "Product[]"
        }
      }
    }
  }
]
```
**Output JSON**

```JSON
{
  "Product" : [ "price", "number" ]
}
```
### | (pipe)

* It allows referencing multiple fields or objects of an input JSON so that, regardless of the name of the field or object, its value is allocated to the same destination in the output JSON.
* It is used in LHS.
* It is used in shift operation.

**Example**
**Input JSON**
```JSON
{
  "Product": {
    "price": "20",
    "ProductNumber": "1234",
    "ItemNumber": "1"
  }
}
```

**Transformation**
```
[
  {
    "operation": "shift",
    "spec": {
      "Product": {
        "ItemNumber|ProductNumber": "Product.Ids",
        "price": "Product.&"
      }
    }
  }
]
```
**Output JSON**
```JSON
{
  "Product" : {
    "Ids" : [ "1", "1234" ],
    "price" : "20"
  }
}
```
### Hash (#)
* It is used in both LHS and RHS.
* In LHS, it has the function of entering values ​​manually in the output JSON.
* In RHS, it is applicable only to create lists and has the function of grouping certain content of the input JSON within the list to be created.
* It is used in shift operation.

Example of # used in LHS

**Input JSON**
```JSON
{
  "product": {
    "name": "Product A",
    "price": 10,
    "manufacturer": "Company A"
  }
}
```

**Tranformation**
```
[
  {
    "operation": "shift",
    "spec": {
      "product": {
        "*": "product.&",
        "#1": "product.itemnumber"
      }
    }
  }
]
```

Output JSON
```JSON
{
  "product" : {
    "itemnumber" : "1",
    "name" : "Product A",
    "price" : 10,
    "manufacturer" : "Company A"
  }
}
```
**Example of # used in RHS**

**Input JSON**
``` JSON
{
  "products": [
    {
      "name": "Product A",
      "price": 10
    },
    {
      "name": "Product B",
      "price": 30
    }
  ]
}
```

**Transformation**
```
[
  {
    "operation": "shift",
    "spec": {
      "products": {
        "*": {
          "name": "products[#2].&",
          "price": "products[#2].cost"
        }
      }
    }
  }
]
```

**Output JSON**
```JSON
{
  "products" : [ {
    "name" : "Product A",
    "cost" : 10
  }, {
    "name" : "Product B",
    "cost" : 30
  } ]
}
```

## modify-overwrite-beta operation

* It allows using predefined functions at 'jolt' to change values and even the type of elements. 
* Functions include basic string and mathematic operations (toLower, toUpper, concat, min / max / abs, toInteger, toDouble, toInt, and can be applied to the origin JSON values.

**Example**

**Input JSON**
```json
{
  "name": "gourav",
  "age": "17"
}
```

**Transformation**
```json
[
  {
    "operation": "modify-overwrite-beta",
    "spec": {
      "*": "=split('',@(1,&))",
      "id": "345"
    }
  }
]
```

**Output JSON**
```json
{
  "name" : [ "g", "o", "u", "r", "a", "v" ],
  "age" : [ "1", "7" ],
  "id" : [ "3", "4", "5" ]
}
```
## String Functions


















