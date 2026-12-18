# Travlr Getaways - CS-465 Full Stack Development

The Travlr Getaways full stack web app that I made in CS-465 using the MEAN stack (MongoDB, Express, Angular, and Node.js) is stored in this repository. It has a website for customers that was made with Express and Handlebars, a REST API that talks to a MongoDB database, and an Angular manager site with a safe login. From module1 to module7, each part of the course is saved on its own branch.

## Architecture

Three kinds of front-end development were used on the project. The customer site began with simple HTML pages that were served as static files by Express. After that, I turned those pages into Handlebars templates. Now, Express builds each page on the server and adds trip data to it before sending it to the browser.... That site opens a new page every time you click on something. Angular was used to make the admin site, which is a single-page app. This script only loads once and then runs in the browser. As the admin works, it only changes parts of the page, like the edit form or the trip cards. All three of them work together because JavaScript runs on the server with Node and Express and in the browser with Angular.

MongoDB was used for the server because it saves data as documents that look like JSON, which is how JavaScript already handles data. The trip doesn't have to be turned into tables and rows before it is saved and sent to the computer. Also, MongoDB is flexible, so I didn't have to change the whole structure of the database to add a field to a trip. I could also add schemas and validation on top of it with Mongoose.

## Functionality

JavaScript is a computer language that runs code, while JSON is just a way to store and send data as text. JSON objects are made up of keys and values, just like JavaScript objects, but they can't hold events or logic. The frontend and backend are linked by JSON. These trips are sent out as JSON by the API and stored in MongoDB as documents. The Express site and the Angular site both read this JSON to show the trips.

During the job, I changed the code several times. First, I put the trip HTML code inside a Handlebars loop that reads from a JSON file. Then, I changed it so that it reads from the database through the API instead. I also took the database code out of the website and put it in its own folder called app_api. This way, both the admin site and the customer site can use the same API. Angular: I separated the trip display into a trip card component that can be used again and again. Because the same code is written once and used everywhere, reusable UI components save time. They also keep the look consistent, and if you fix something in one place, it gets fixed everywhere in the app.

## Testing

For each action, the API uses a different HTTP method. You can get trips with GET, add trips with POST, change trips with PUT, and get rid of trips with DELETE. A URL like /api/trips or /api/trips/:tripCode is used to send each one to an endpoint. I checked each Postman endpoint to make sure it sent back the right data and status code, like 200 if a trip was found and 404 if it wasn't. To make sure the changes were saved, I also used MongoDB Compass. It was harder to test after adding security because POST, PUT, and DELETE now need a JSON Web Token. To try them, I had to make a user account, log in to get a token, and then use that token as a bearer in every request. I made sure the API blocked the same requests with a 401 error when I tried them without a token as well.

## Reflection

Because it taught me how each part of a web app works together, from the database to the server to what the user sees, this class helped me reach my goal of becoming a software developer. I mostly worked in Unreal Engine before this, which takes care of a lot of that for me. It taught me how to make a REST API, set up and seed a NoSQL database, make an Angular single-page app, and protect it with logins and tokens. It got easier for me to use Git branches, test with Postman, and fix mistakes when tools or versions didn't match the guide. A lot of job postings for developers ask for these skills, and having a fully functional project on GitHub gives me something real to show potential employers.
