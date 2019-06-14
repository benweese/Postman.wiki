Console is a very useful tool in any development environment. If you run a mac they have one in the Utilities folder and you can use this when running native apps. All IDE's have a console output for the developers to look at. Postman is no exception, it has a console but it is not always useful when running your test. For this we can log items to the console using `console.log('string');`, `console.info('string');`, and `console.warn('string');`.

## `console.log('string');`
So sometimes when running your test the test will fail and you won't be able to know why. A good example of this is when running a test against the schema(see [Validating Schema](https://github.com/benweese/Postman/wiki/Validating-Schema) for more info). When validating schema you will go through ever return item and compare it to what type of data it should return. If the schema fails how will you know what item in that list failed?
```
pm.test("Has correct schema", function() {
       pm.expect(jsonData.str).to.be.a("string");
       console.log('Str is: ' + jsonData.str);
       pm.expect(jsonData.numArray[0]).to.be.a("number");
       console.log('numArray 0 is: ' + jsonData.numArray[0]);
       pm.expect(jsonData.numArray[1]).to.be.a("integer");
       console.log('numArray 1 is: ' + jsonData.numArray[1]);
       pm.expect(jsonData.bool).to.be.a("boolean");
       console.log('bool is: ' + jsonData.bool);
});
```
The above code might error if bool becomes a string, but now we can look to the console and read each line to find out where the test failed instead of just seeing `AssertionError: expected false to be truthy`

## Other forms of Console Logging
Each of the below take in a string and you can add your other data to the logs like we did in the above code.
- `console.info();` outputs information messages
- `console.warn();` outputs warning messages
- `console.error();` outputs error messages