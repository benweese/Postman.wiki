There will be test that you add to almost every call you make when testing an API these are test which I prefer to us [Reusable Code](https://github.com/benweese/Postman/wiki/Reusable-Code)for. 

## Response Code
One of the first test you will run is to see if you get a valid response. Your API documentation should state what each return is for. If you don't know then test for a 200 as that is the most common successful code.

`tests["Status code is 200"] = responseCode.code === 200;`

If you want to learn more about the codes you can go [HERE](https://restfulapi.net/http-status-codes/) and read about them. Common error ones are 400 for a bad request and 500 for internal server error. The most popular of course is 404 for not found.

## Response time
Next you want to check if the API is coming back in a decent amount of time. Most common is 200ms but I like to give it some breathing room with 500ms. Sometimes if alot of data is rendered or your application is in no hurry you can go to 2000ms or 2 seconds.

`tests["Response time is less than 500ms"] = responseTime < 500;`

## Json Array is not empty
This test to see that when the Json is returned to you that it is not empty. Sometimes you will get a [] so that is why it is greater then 2.

`tests['JSON array is not empty'] = (responseBody.length > 2);`

## Valid Json
This checks if the body exist and if it is valid. You might ask if the above test that. It does not. If what is returned is not valid Json than it won't error. Also nothing is valid Json.

```
pm.test(environment.requestName + "Response must be valid and have a body", function () {
            pm.response.to.be.json; // this assertion checks if a body  exists
});
```

## Errors
Here we test to see that the code does not error. You want to run this normally with a 200 because you don't want to get back json that is an error.

```
pm.test(environment.requestName + "Response does not error", function () { 
  pm.response.to.not.be.error; 
  pm.response.to.not.have.jsonBody("error"); 
}); 
```

However with a 400 you want to get back an error so this is what you would use.

```
pm.test(environment.requestName + "Has correct schema", function() {
  pm.response.to.be.error;
});
```