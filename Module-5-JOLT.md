# JOLT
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
* **Shift**
* **Default**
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
Its use consists in navigating the JSON structure to the desired level and inserting the field or object with its respective value.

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
    "dob" : " "
  }
}
```







