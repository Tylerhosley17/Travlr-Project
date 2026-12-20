# Travlr Getaways – CS 465

## Architecture

Throughout this course, I worked with a few different ways
of developing the frontend of a web application. For the
customer-facing website, I used Express, HTML, JavaScript,
and Handlebars templates. For the administrative side, I
used Angular to create a single-page application (SPA).
One of the biggest differences I noticed was that Angular
allowed me to update information and navigate between
different views without reloading the entire website.
This made more sense for the administrative side because
users need to be able to add and edit trips efficiently.

We used MongoDB because it stores data in documents
instead of traditional tables. This worked well for the
project because the trip information could be stored in
a format similar to JavaScript objects. It also provided
flexibility if changes or additional fields needed to be
added to the trip information later on.

## Functionality

Before this course, I understood JavaScript but did not
fully understand how JSON was used to connect different
parts of an application. JavaScript is a programming
language, while JSON is a format used to store and
exchange data. In this project, JSON allowed the frontend
and backend to communicate when retrieving, adding, or
updating trip information.

There were several points throughout the project where
I had to reorganize my code. One example was using
Handlebars templates and partials instead of repeating
the same HTML on multiple pages. I also separated the
backend into routes, controllers, and models, which made
it easier to figure out where problems were coming from.

Using reusable components in Angular was also helpful
because I did not have to write the same code every time
I wanted to display trip information. It kept the
application consistent and made changes easier to manage.

## Testing

Testing was probably one of the areas where I learned
the most throughout this project. I became more familiar
with how GET requests retrieve information, POST requests
add new information, and PUT requests update existing
information. These requests are sent to specific API
endpoints, such as /api/trips.

One issue I ran into was getting newly added trips to
actually save to the database. At first, the trips appeared
on the administrative page, but they disappeared after
I refreshed it. I had to work through the issue and check
how the Angular application was communicating with the
backend. This taught me that just because something looks
like it is working on the frontend does not necessarily
mean it is working correctly behind the scenes.

Adding security made testing a little more complicated.
I had to consider not only whether a request worked, but
also whether the user should be allowed to make that
request. Authentication helps prevent unauthorized users
from making changes to the application. Testing successful
requests, unauthorized requests, and the HTTP status codes
returned by the API is important to make sure both the
application and its security features are working properly.

## Reflection

Looking back at this course, I think the biggest thing I
gained was a better understanding of how all the pieces
of a full stack application fit together. I had worked
with different programming concepts in previous courses,
but this project gave me the opportunity to bring those
skills together into one working application.

There were definitely times when I got frustrated trying
to figure out why something was not working, especially
when connecting the administrative application to the
database. However, working through those problems helped
me become more comfortable troubleshooting and figuring
things out on my own.

As I finish my computer science degree and look toward
a career in software engineering or data analytics, I
feel that the experience I gained in this course will be
valuable. I now have more hands-on experience with Angular,
Express, Node.js, MongoDB, API testing, authentication,
and Git. I also have a completed project that I can show
potential employers and explain how I developed it,
what challenges I encountered, and how I worked through
them. Overall, this course helped me become a more
confident and well-rounded developer.
