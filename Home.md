Welcome to the Itinerary wiki!

# Feature - API
You can find API after starting springboot at: http://localhost:8080/swagger-ui.html#/
* > GET /itinerary/weather?city={cityName}&date={tripDate}
* > POST /itinerary/plan/add
* > GET /itinerary/plan/list
* > GET /itinerary/plan/list/{planId}
    
# Problems
* Solve CORS problems.
* Time zone.
# TODO
## 1.Use logical deletion
   Define baseEntiy including 3 columns: 
   * a. delFlag(0-existing resource, 1-deleted resource)
   * b. creation time.
   * c. last modified time.
## 2.Define unified response format
  * a. status code
  * b. message 
  * c. data/result - include current response body.
## 3. Investigate more on third party API.
  Currently, I am using the following API and By default, it only returns one city weather information even if there are many cities with the same name but in different countries.
> api.openweathermap.org/data/2.5/forecast?q=

After investigating, I find this API returns all cities with same name:
> https://openweathermap.org/data/2.5/find

So I should use this API first to list all cities with different country codes and then use city+countryCode as input parameters in the previous API to list all weather information. But due to a tight schedule, I didn't do this.

## 4. Login and Authentication.

