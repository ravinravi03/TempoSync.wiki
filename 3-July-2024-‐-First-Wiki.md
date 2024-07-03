Hey there, This wiki is made to document my progress with my TempoSync project. As of today, I have made endpoints to interact with the Spotify API and persist and modify data held in the MongoDB database. I have also created a utility function that will encrypt the accessToken and the refreshToken given to the front end by the Passport.js authentication process.
As of now, the backend is operating on port 5050 and the frontend is operating on port 5173.

I have also made a Figma prototype for how the front end will look like: https://www.figma.com/design/H9IEEEOjlh8BvKjWScp05c/Untitled?node-id=0-1&t=5aNYuoCj4EdJKLmZ-1

## The goals for this project are as follows:
* Ability for users to see their playlists
* Ability for users to filter their existing playlists by tempo
* Can view the tracks in a user's playlist
* Can add filtered playlists to a collection of drafted playlists or publish them to their Spotify account
* Can edit details of a drafted playlist

## Aspirational Goals:
* Search function
* User can add and remove songs to a favourites list
* The home page will display recommendations
* The header will have a tempo range selector and all recommendations and songs displayed on the home page will be of that range

