
```java

JSONFactory factory = JSONFactory.newFactory();
JSONParser parser = factory.newParser();

JSONNode result = parser.parse(new URL("https://raw.githubusercontent.com/xmljim/JSON-JEP/master/src/test/resources/books.json"));

//convert to either a JSONObject or JSONArray.  It will be either one of these
if (result instanceof JSONObject) {
    JSONObject jsonObj = (JSONObject)result;
} else {
    JSONArray jsonArr = (JSONArray)result
}
```

