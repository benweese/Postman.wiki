# //ToDo

## Postman Validator
```
pm.test("Has correct schema", function() {
       pm.expect(jsonData.str).to.be.a("string");
       pm.expect(jsonData.numArray[0]).to.be.a("number");
       pm.expect(jsonData.numArray[1]).to.be.a("integer");
       pm.expect(jsonData.bool).to.be.a("boolean");
});
```
## Tiny Validator
```
var jsonData = JSON.parse(responseBody);
var schema = {
   "properties": {
      "status": {
         "type": "string"
      },
      "totalResults": {
          "type": "number"
      },
      "articles": {
         "type": "array",
         "properties": {
             "source": {
                 "id": {
                 },
                 "name": {
                    "type": "string"
                 }
            },
            "author": {
               "type": "string"
            },
            "title": {
               "type": "string"
            },
            "description": {
               "type": "string"
            },
            "url": {
               "type": "string"
            },
            "urlToImage": {
               "type": "string"
            },
            "publishedAt": {
               "type": "string"
             //"format": /^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}Z$/
            },
            "content": {
               "type": "string"
            }
        }
     }
  }
};
pm.test('Schema is valid', function() {
   tests["Schema is valid"] = tv4.validate(JSON.parse(responseBody), schema);
});
```
