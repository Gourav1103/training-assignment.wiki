# JOLT
Jolt (JsOn Language for Transform) is a transformation library, written in Java that allows a developer to convert one JSON structure to another. Jolt provides a set of transformation types, each with their own DSL (called specifications), that define the new structure for outgoing JSON data.

## Why Jolt?
JSON is a language independent data format, commonly used for client-server communication especially when it comes to web-services, configuration-files, other data-descriptors, etc. The incoming JSON data simply needs to be formatted or re-labeled for use in another system or repository, such as Hive, HBase, MongoDB or Elasticsearch.

Before Jolt, input JSON had to go through various conversions before getting the JSON output:
Input JSON -> XML -> XSLT/STX -> XML -> JSON Output

After Jolt, only the Jolt specification file (in JSON format) needs to be written and applied to input JSON to get the JSON output.
Input JSON -> spec.json -> JSON Output