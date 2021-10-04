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