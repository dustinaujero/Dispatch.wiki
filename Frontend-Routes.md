# Component Structure
* Root
  * App

# App Structure

Logged Out
  * `/` 
    * Home Page
  * `/signup`
    * SignUp-SessionForm
  * `/login`
    * LogIn-SessionForm

Logged In
  * `/channels/@me`
    * ServerIndex
    * DirectMessagesIndex
      * DirectMessagesShow
   
  * `/channels/:server_id/:channel_id`
    * ServerIndex
    * ServerShow
      * ChannelIndex
    * ChannelShow
      * MessageIndex   
    * UserIndex
