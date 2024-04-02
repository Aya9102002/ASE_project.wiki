# Tools

**Our project was developed using the Node.js framework in the Visual Studio IDE, with MySQL serving as the database. Also we used Postman app to test and interact with the APIs during the development process.**

## Weather API Integration

**Introduction**

The Weather API Integration provides an endpoint to fetch weather data using the Open Weather API. This integration allows users to retrieve weather information for a specified city.

**Implementation Details**

* The API utilizes the Axios library to make HTTP requests to the Open Weather API.
* Asynchronous operations are handled using async/await to ensure proper flow control.
* The API endpoint is implemented using Express.js for routing and handling HTTP requests.


**Usage**

Users can interact with the Weather API Integration endpoint by sending a GET request to the specified route (/api/weather/:city). The city parameter should be replaced with the desired city name.

**We used the Weather Api, because some crafts require the craftsman to be familiar with the atmosphere before he begins his work**

