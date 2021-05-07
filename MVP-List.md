# MVP List

GuildBoard is a clone of the popular voice, video and text communication service known as Discord. The main purpose of this application is to provide groups of like-minded individuals unified by a shared interest or purpose (a Guild) to come together and discuss their thoughts and ideas instantaneously on a shared server/platform (a Board). 

Component Hierarchy Rough Draft: https://imgur.com/kFmLLJw

## Hosting on Heroku (0.5 Days)

## Splash/Authentication (1.5 Days)
- Landing page (root route url) will display differently for logged in and logged out users. 
- Logged out users are greeted by a welcome page with general information about GuildBoard and Sign Up / Log In buttons.
- Logged in users will be redirected to the main page of the application.  
- Users will be able to sign up and create a new user profile, log in with an existing username, or log in with a demo user profile. 
- When signing up, users must enter a valid & unique username and password. Before being logged in, they will also be prompted to upload an image url for their avatar.
- Users attempting to sign up or log in with invalid credentials will be displayed appropriate error messages and redirected to the sign up or log in pages. 
- Users who are not logged in will not have any access to the application aside from the landing page. 

## Servers (Creation / Joining) and Server Sidebar (1 Days)
- Servers are essentially 'platforms' that contain text channels (or 'chat rooms').  
- Logged in users will be able to create a new server, join an existing one, delete an existing one, or leave one that they are a member of. 
- New users will be automatically joined to certain default servers. 
- Leftmost static server sidebar holds a list of buttons of the different servers the currently logged in user is joined to. 
- At the bottom of the server sidebar are two buttons: 'Add a Server' and 'Explore Public Servers' 
  * Add a Server: Users can create a new server with a custom name, description, and image url. 
  * Explore Public Servers: Renders a server index page to the user displaying all of the different servers (name, description and image) that have been created by other users. Simply clicking on a box containing the server's information will join the current user to that server.

## Text Channels and Channel Sidebar (1 Day)
- Channels are essentially the public chat rooms that live in a server. A channel's routes will be nested to a server's. A server can have as little as one or several channels.
- A user can click on any of the servers they are joined to in the server sidebar to enter the server and view all of its channels.
- Each server will have a default 'general' text channel upon creation. However, a server can have several text channels that any member of the server can create and delete. The 'general' channel cannot be deleted.
- By default, when entering a server, the user will be displayed the default 'general' channel of that server. 
- There is a channel sidebar to the right of the server sidebar that displays all of current server's channels.
- User can click on any of the channels in the channel sidebar to display the chatroom for that channel in the main chat component of the application. 

## Main Chat Area (3 Days)
- Logged in users can type text and create/send instant messages in a server's channel. Messages are sent on an 'enter' key stroke. 
- Users can view main chat rooms of any channel of any server they are joined to.
- Main Chat Room will update and display new messages in real time meaning new messages sent by other users will be displayed without having to refresh. 
- All messages will show time stamp or date sent. In essence, if message was sent on current date or previous day, the time stamp will read: 'Today at 10:53 PM'. if message was sent before the previous day, time stamp will only read the date: '4/25/2021'. 
- Users can delete their own messages in the main chat rooms. 
   
## Direct Messaging & DM Sidebar (2 Days)
- Logged in users will be able to message another user privately in a direct message.
- Users will have access to their direct messages index page by clicking a home icon located at the top of the server sidebar.
- Direct messages are displayed as a list of other user's usernames in the direct messages sidebar (same location as channel sidebar, server sidebar always shown).
- Clicking on another user in DM sidebar will open up direct message communication with that user in the Main Chat Area.
- Users can right click another user's name in the server main chat or in the server member sidebar and click 'message' to open up direct message with that user.
- If a another user opens up direct message channel with another user, a direct message will be automatically created for that other user. 

## Server Member Sidebar (0.5 days)
- Displays a list of all of the users who are joined to the server the user is currently viewing. 
- Clicking on any username will redirect to the current user's show page and open the direct message communication with that user (same functionality as clicking their username from the direct message sidebar from within User show page). 
- If current user does not have an existing direct message chat with the selected user, it will be created.

## User Show Page (0.5 days)
- Clicking a gear icon in the bottom of the channel / direct message sidebar will open up user show page. Current user will be able to edit their username and log out here. Upon logout they will be redirected to the landing page. 

## Production README (0.5 days)

# Bonus

## Voice Channels
- User will be able to create voice channels within a server.
- User will be prompted by the browser for permission to use microphone. 
- Users who are in the same voice channel will be able to communicate via voice. 

## Emojis and GIFs
- User will be able to click an emoji or GIF button to open a menu of emojis or GIFs to send in a channel's chatroom. 