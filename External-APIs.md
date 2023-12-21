This app utilizes three different external APIs: Airbnb, Booking.com, and ChatGPT. 


## Airbnb

The Airbnb API functions by receiving an GET request with four parameters: a destination (location), arrival data (checkin), departure date (checkout), and the number of people (adults). There are additional parameters available to further refine the search but we decided to include the ones listed above for simplicity. The image below consists of the GET request and is from the [RapidAPI](https://rapidapi.com/3b-data-3b-data-default/api/airbnb13/) Airbnb API page which is how we accessed this API. 


<img width="481" alt="Screenshot 2023-12-20 at 8 04 30 PM" src="https://github.com/mboekamp03/TripWise/assets/98491428/9cd3b4e5-5ccc-49c3-9cd1-96f4e1c804fd">

The API response comes in the form of a JSON object which consists of an array of Airbnb options. We set the array to a variable so we can easily access each element of the list. In our app, we only use a small number of the JSON objects included in the response. We access each of these using the get object of block in Thunkable. The image below is a piece of the code used to dynamically create elements for each Airbnb listing in the list. 

<img width="753" alt="Screenshot 2023-12-20 at 8 11 19 PM" src="https://github.com/mboekamp03/TripWise/assets/98491428/46d0ec9d-352e-47dd-9340-cff25332aa02">


## Booking.com Hotels 

The first endpoint we access from the Booking.com API is [Search Hotels By Coordinates](https://rapidapi.com/DataCrawler/api/booking-com15/) which allows us to get hotel data for an area. The GET request for this endpoint consists of five parameters from our end: latitude and longitude of the location (latitude, longitude), arrival date (arrival_date), departure date (departure_date), and distance from latitude and longitude provided (range). As with the Airbnb API, there are additional parameters that can narrow down the number of response that we decided to not include. The image below shows the format of the query parameters.

<img width="505" alt="Screenshot 2023-12-20 at 8 16 48 PM" src="https://github.com/mboekamp03/TripWise/assets/98491428/b89f8487-0674-42b1-b9c7-618626276160">

Similar to the Airbnb API response, the Booking.com hotels response includes an array of hotel options. In our code, we set the response to a variable and then we access the list by using the get object from block. We then iterate through each listing extracting the necessary data. The image below shows some of the code that is used to do this.

<img width="920" alt="Screenshot 2023-12-20 at 8 19 50 PM" src="https://github.com/mboekamp03/TripWise/assets/98491428/9d67cbf8-fc55-4ec6-9e48-86215ea97e4b">

## Booking.com Flights

The second endpoint we used from the Booking.com API is [Search Flights](https://rapidapi.com/DataCrawler/api/booking-com15/). The Search Flights endpoint takes in several query parameters. The ones we use are departure airport (fromId), arrival airport (toId), departure date (departDate), and currency (currency_code). As with the other GET requests, there are additional parameters we don't utilize to keep simplicity. The image below is the format of the GET request. 

<img width="508" alt="Screenshot 2023-12-20 at 8 37 20 PM" src="https://github.com/mboekamp03/TripWise/assets/98491428/48894343-06fb-45f5-8eb3-0ecaeee5fd73">

The Booking.com flight API includes an array of available flights called flight options. We iterate through this to get all flight values. From here, we dynamically create elements to display the necessary information on the flights screen. The image below contains a part of the code we use to display the response information.

<img width="1122" alt="Screenshot 2023-12-20 at 8 41 42 PM" src="https://github.com/mboekamp03/TripWise/assets/98491428/7f87ae01-0cb6-4d8e-8dc0-354f925a24e4">

## ChatGPT

We utilize the ChatGPT API to create a travel plan for the destination the user selected. The implementation of this one was very simple and only included basic prompt engineering to implement. The image below contains the blocks to generate the ChatGPT response.

<img width="590" alt="Screenshot 2023-12-20 at 8 46 15 PM" src="https://github.com/mboekamp03/TripWise/assets/98491428/20071b73-4c51-4f65-b90c-f2d8cffab490">
