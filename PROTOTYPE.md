Welcome to the wbdv-sp20-group8-final-project wiki!

# API Description
## Google Places API:
Introducing the API:
The following place requests are available:

1. Place Search returns a list of places based on a user's location or search string.
2. Place Details returns more detailed information about a specific place, including user reviews.
3. Place Photos provides access to the millions of place-related photos stored in Google's Place database.
4. Place Autocomplete automatically fills in the name and/or address of a place as users type.
5. Query Autocomplete provides a query prediction service for text-based geographic searches, returning suggested queries as users type.

Each of the services is accessed as an HTTP request, and returns either an JSON or XML response. All requests to a Places service must use the https:// protocol, and include an API key.


## Google Maps JavaScript  API:
The Maps JavaScript API lets you customize maps with your own content and imagery for display on web pages and mobile devices. The Maps JavaScript API features four basic map types (roadmap, satellite, hybrid, and terrain) which you can modify using layers and styles, controls and events, and various services and libraries.

Adding a Google Map with a Marker to Your Website:

You can load the Maps JavaScript API into your web page, write your own JavaScript that uses the API to add a map with a marker on it.

# Search Criteria
## Find Place Requests
A Find Place request takes a text input and returns a place. The input can be any kind of Places text data, such as a name, address, or phone number. The request must be a string. A Find Place request using non-string data such as a lat/lng coordinate or plus code generates an error.

API request in our program of Find Place examples:
The following example shows a Find Place request for "Museum of Contemporary Art Australia", including the photos, formatted_address, name, rating, opening_hours, and geometry fields:

https://maps.googleapis.com/maps/api/place/findplacefromtext/json?input=Museum%20of%20Contemporary%20Art%20Australia&inputtype=textquery&fields=photos,formatted_address,name,rating,opening_hours,geometry&key=YOUR_API_KEY


## Place Photos Requests
All requests to the Place Photo service must include a photoreference, returned in the response to a Find Place, Nearby Search, Text Search, or Place Details request. The response to these requests will contain a photos[] field if the place has related photographic content.
 
API request in our program of Place Photos examples:
An example request is shown below. This request will return the referenced image, resizing it so that it is at most 400 pixels wide.

https://maps.googleapis.com/maps/api/place/photo?maxwidth=400&photoreference=CnRtAAAATLZNl354RwP_9UKbQ_5Psy40texXePv4oAlgP4qNEkdIrkyse7rPXYGd9D_Uj1rVsQdWT4oRz4QrYAJNpFX7rzqqMlZw2h2E2y5IKMUZ7ouD_SlcHxYq1yL4KbKUv3qtWgTK0A6QbGh87GB3sscrHRIQiG2RrmU_jF4tENr9wGS_YxoUSSDrYjWmrNfeEHSGSc3FyhNLlBU&key=YOUR_API_KEY

## Add a map with a marker
For the reason that example is too long, the link has been provided below:

https://developers.google.com/maps/documentation/javascript/adding-a-google-map

# Summary Results

After client of this program has put the name of university target on the search bar, and program will call the Google Places API. And it will fetch the latitude and longitude information of this university as well as the photo reference simultaneously. The detailed information about target university's search results including its address, rating and reference photo will show on the webpage. 

Then the program will call Google Map JavaScript API to accept the input of latitude and longitude information, and returns a map with the university's location marker on the website.

# Detailed Results

## Search Example:
When the client has input the NEU in the search bar, then the university's detailed information including the University's name, detailed address, rating and the reference photo will show up on the webpage. And one map with the NEU's location marker will render at the bottom of this webpage.
 
