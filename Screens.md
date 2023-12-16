## Sign up/Sign in screen
![Screenshot from 2023-12-04 12-26-40](https://github.com/mboekamp03/TripWise/assets/55963487/d5d36a51-98ad-466e-b5a6-4292cbf03b3e)

In order to be able to use the Tripwise app, a user must have an account. If a user does not have an account for Tripwise, they can sign up for one by filling the information out in the input fields and then clicking on the sign up button. This button will take the data input into the app and push it to to firebase database in order to store the user's information under the authentication database within firebase. 

![Screenshot from 2023-12-04 12-26-56](https://github.com/mboekamp03/TripWise/assets/55963487/3802236b-cb55-4343-8f42-4a6c79f96c4c)

This is what our blocks look like for the sign up/sign in screen. In here we have different sets of variables which are app variables as well as stored variables. App variables are going to be the ones that will be stored in our firebase database and stored variables are going to be local to the app. Some of the app variables are just used for the sole control of what screen you are currently on and what options populate to that screen by using logic. The stored variables are for users to save their sign in data into the application in case they want to remember their account information. To the right, the blocks in purple, you can see 2 functions which are sign up and sign in. This is where the magic of our sign up or sign in screen comes in. 

The first function which is sign up does a check to make sure that the password input by the user in both the password input box and the password confirmation input box matches, if not, the program will show an error code in the error label that is at the bottom of the screen. If the passwords do match, then that function initializes the firebase sign up function which takes the email input and password input and sends those values over to firebase to be stored, however, before that is stored in firebase the user must verify their account on their email. 

The other function from this screen is sign in. The sign in function calls a firebase function in which the user email and password input are taken. Then it goes through some set of conditionals in case the email was not verified, password is wrong..etc. If the password is right and the user has verified their email, then the user is going to be able to sign in into the app and this should take them to the selection screen. In which they will be met with two options

## Selection screen
![Screenshot from 2023-12-04 12-27-15](https://github.com/mboekamp03/TripWise/assets/55963487/8aa84aeb-befa-48f5-a7a3-a3b0dabc0225)

The selection introduces the user to 2 different concepts in our apps: searching all the destinations supported by Tripwise or taking a personality Quiz. If you choose to search for the destinations, you will then be redirected to another screen named "Destination List" in which you will be able to see our currently supported destinations which are: Texas, Rhode Island, California, Boston, New York City, Miami, Hawaii, Chicago, Washington DC and Ogunquit Maine. 

The second option is the one where the magic of our program works: the personality quiz. We have created a personality-like quiz that the user has to answer and depending on their response they will be getting a list of results to what destinations our algorithm recommends to the user based on their needs. By clicking on the quiz button on the selection screen, you will be sent to the quiz screen which the user then has to fill out and submit. 

![Screenshot from 2023-12-04 12-27-33](https://github.com/mboekamp03/TripWise/assets/55963487/7afd52c3-f7ee-44c1-9447-7c2b01d4fa58)


The code for this screen is very simple. The only moving components here are two buttons that will send you to the appropriate screen based on what you click. If you click on search destinations, you will be sent to a list of destinations supported by the app. If you click on quiz, you get directed to the quiz.

## Quiz screen
![Screenshot from 2023-12-04 12-27-55](https://github.com/mboekamp03/TripWise/assets/55963487/c83a77c2-9ebc-47d1-8bb3-7c97015c6b2e)

This is the main component of our program: The quiz screen. The quiz screen is essentially a screen that contains over 20+ different options and settings that you can choose or input that will go through our algorithm we have inside the cloud which will then return some suggested vacation places to the user based on the needs they stated on the quiz. This quiz was made from some of the most frequently asked questions about taking a vacation since we wanted to make sure that the questions on the quiz were meaningful and that the user can relate to them. Once the user has finished the quiz, they click on the submit button which will take their quiz answers and store them inside of our firebase realtime data base.

![Screenshot from 2023-12-12 10-35-27](https://github.com/mboekamp03/TripWise/assets/55963487/338f4c7e-5c4f-4f6e-9af4-06569b1581ff)


These are the blocks for our quiz screen. The user will fill out the quiz and the relevant values will change (for example, clicking on a checkbox or adjusting the weather slider). Once the user is done with the quiz, the user then clicks the submit button which then takes every value in the quiz and uploads them into firebase under the user's realtime database. This will then direct the user to the load screen.

## Destination List
![Screenshot from 2023-12-07 09-37-15](https://github.com/mboekamp03/TripWise/assets/55963487/399efbf9-d181-4906-8cad-529b7e450b44)

This is the destination list screen. This screen is the one that you get redirected to in case you choose to not take the quiz. This screen contains all of the currently supported destinations available on Tripwise. As more destinations get added, these will be reflected here. The main purpose of this screen is for the user to scroll through and see if any of the destinations seem appealing to them. Once they click on a destination, lets say Boston, it will redirect the user to the Boston screen which will contain more information about the destination for the user to read. From There they would be able to find more information about the destination. 

![Screenshot from 2023-12-07 09-37-29](https://github.com/mboekamp03/TripWise/assets/55963487/dc4b3655-5201-44ed-9b69-470a7e4726fc)

These are the blocks that make up this screen. This screen essentially just sends user to the desired destination if they click on the box with the destination name. For example, if the user chooses New York City, the app will take the user to the New York City screen. Essentially each button on the blocks here will just take you to the desired screen.

## Load/Results screen
![Screenshot from 2023-12-04 12-29-38](https://github.com/mboekamp03/TripWise/assets/55963487/1fafa94a-a45b-41da-b1e6-e7951ebedf6b)
![Screenshot from 2023-12-07 11-12-14](https://github.com/mboekamp03/TripWise/assets/55963487/230068af-0616-4ae3-b369-f38e9d3065a8)

This screen serves as both a screen that shows results and a loading screen while the results are being calculated. In the screens code blocks, a GET request is sent to a cloud function with the user's id as a query parameter, and this should result a list of the three most compatible destinations in the response based on what they answered in the quiz. Assuming the request is successful, the information is cleaned, parsed, and the names of the destinations are then places on navigation buttons that will navigate to the corresponding page, and all of the relevant page elements are rendered visible. If the request is unsuccessful, the error is displayed on the page.

## Sign out screen
![Screenshot from 2023-12-04 12-31-29](https://github.com/mboekamp03/TripWise/assets/55963487/c1ab975d-300c-4095-95ea-2498175887c1)

This is the sign out screen which we also like calling the session screen. This is a screen which allows the user to sign out of the app in case they are done using the app or reset their password in case they would like to reset their password. It is a simple screen and it only contains two buttons.

![Screenshot from 2023-12-04 12-32-14](https://github.com/mboekamp03/TripWise/assets/55963487/4cc9c292-1333-4060-9ed0-4310615b5935)

These are the blocks that compose the sign out screen. Essentially, if the user clicks on sign out, the app will then take the user back to the sign in screen if the user successfully signed out. This is done by the firebase sign out function which logs out the user from the app or it shows an error in case there was an error during the sign out process. Otherwise if the user clicks on the change password button, this initializes a firebase reset password procedure which will send a password reset link to the user's email address.

## Destination screens
![Screenshot from 2023-12-12 10-22-37](https://github.com/mboekamp03/TripWise/assets/55963487/8f07950c-53a2-4ee2-a6a5-a36fcc678d79)

![image](https://github.com/mboekamp03/TripWise/assets/55963487/3ed1ba4c-f5d1-4566-bd3b-b6f4926b9323)

This is a destination screen. We have a total of ten for this version of our project, and it contains the name of the location, some pictures, and a brief description. It also allows the user to navigate to a page that contains lodging information.

## Destination List Dates
![image](https://github.com/mboekamp03/TripWise/assets/55963487/d864395d-1b94-4c22-86b7-a860ced68ec3)

![image](https://github.com/mboekamp03/TripWise/assets/55963487/1ce94c5c-3f6a-47a7-b08e-de5420a0378d)

This screen is used when viewing destinations from the "Selection Screen" and allows the user to specify departure and return dates. This is so that the APIs can function properly, as they require dates as a part of the API GET request.

## API Selector
![image](https://github.com/mboekamp03/TripWise/assets/55963487/a2b6f1ac-e66f-46c0-9911-f652f97f45da)

![image](https://github.com/mboekamp03/TripWise/assets/55963487/f246cda8-f446-4e0e-abfd-8842871a3d5c)

This screen is reached through any of the destination screens by pressing the "See Available Lodging" button, and allows the user to view either Airbnbs or hotels that are available in the area.

## Destination-Airbnb
![image](https://github.com/mboekamp03/TripWise/assets/55963487/b7dbdb54-a2ad-4beb-b8bb-51a40e0b8ad0)

![image](https://github.com/mboekamp03/TripWise/assets/55963487/c6638012-9283-4dce-bd4c-6ad40e9274f2)

This screen is responsible for displaying available Airbnbs for the selected destination. It makes a GET request to the Airbnb API and dynamically creates elements on the screen corresponding to each destination by using the information returned in the HTTP response.

## Destination-Hotel
![image](https://github.com/mboekamp03/TripWise/assets/55963487/c4cd026a-ac58-445c-811f-b193b898ba5b)

![image](https://github.com/mboekamp03/TripWise/assets/55963487/c668a334-e224-4a7c-b56d-cc26bf7a5739)

This screen is responsible for displaying available hotels for the selected destination. It makes a GET request to the Booking.com Hotels API and dynamically creates elements on the screen corresponding to each destination by using the information returned in the HTTP response. It also contains coordinate information for each destination, as the API requires each destination to be represented as a set of coordinates in the GET request.