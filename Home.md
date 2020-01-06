 #          Welcome to the API_TESTING wiki!

The main task of our project is to test working functionality of the weather web service(https://weather.api.here.com).
## Documentation
full documentation provided by HERE:
* https://developer.here.com/documentation/weather/topics/request-constructing.html
## Libraries
We are using 
* REST Assured 
* testNG 

libraries for testing and validating REST services in java.
## Test goals and strategy
In our project we want to do validation and functional tests to confirm that the web service (https://weather.api.here.com) is working properly.
Our test strategy will be based on methodical and analytical approach to tests to check if the API is responding properly according to the documentation. Most of the test will be focused on testing path and query parameters.
## Test cases
In our validation test of API we want to check:
1. Test to check Optional and Mandatory parameters. In this test we want to check if we have the required number of mandatory parameters (app_id ,app_code ,product, one of the location parameters) and also that we can omit any of the optional parameters.
2. Test all possible HTTP methods: GET, HEAD, POST, PUT, DELETE, CONNECT, OPTIONS, TRACE, PATCH. In our test we shouldn't be allowed to modify or delete content of the data, hence only GET request should give 200 OK HTTP response code.
3. Test all possible variations of app_id, app_code and product to test that authentication goes as we intend. Also, we want to verify that our variable(is not caching) doesn't keep last used value.
4. Test sensitiveness of query parameter name. Check different configuration of capital and small letters also if parameter name is supported by documentation.
5. Test sensitiveness of given query parameters values. We  want to verify that values of query parameter supports different case(latitude and longitude, name or zip code must be present)
6. Check the results in case of duplicated query parameters.
7. Test values that shouldn't be supported. For example, values that are not supported by World Geodetic System(latitude and longitude, name or zip code).
8. Test latitude and longitude parameters. We should check if full spectrum WGS values are supported For example max and min value of latitude and longitude.
9.check the result in case when only one of latitude/longitude parameter is present in the query.