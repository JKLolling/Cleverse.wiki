MVP Feature List and some stretch goals

## 0. Splash Page
 * Displays a list of recently added songs 
 * (BONUS) Displays a list of most active users 

## 1. Tracks
  * Each track will have it's own page. At the top of the page will be a banner including the song name, the album cover and the artist.
  * Below the banner will be the lyrics. 
  * To the left of the lyrics will be the song annotations (which default to a general commentary about the song). Below the annotation will be the number of likes/dislikes. 
  * Below the lyrics will be a comment section. Below each comment will be it's number of likes/dislikes. 
  * Sections of lyrics that have annotations will be highlighted. When users click on those sections, annotations will appear on the right.
## 2. Annotations
  * If the user is not signed in:
    * Then when the user highlights a portion of the lyrics a button will appear on the right saying 'Sign in to Begin Annotation'
    * Clicking on that button will redirect the user to the login page. 
  * If the user is signed in
    * Then when the user highlights a portion of the lyrics a button will appear on the right saying 'Begin Annotation'
    * Clicking on that button will open up text box where the user can type in an annotation 
    * If the user does not highlight any text, then there will a be a 'song bio' text field at the top right of the lyrics where they can put the 'general song commentary'
    * If the user submits an annotation, then that annotation becomes attached to that lyrical snippet.
    * User can edit or delete their own annotations any time they want
## 3. Comments
  * If the user is not signed in:
      * Then the text field in the comment section will read 'Please sign in to leave a comment'
      * The users will be unable to click on that input.
  * If the user is signed in
    * Then they can leave a comment and submit it.
    * Users can delete or edit a comment any time they like. 
## 4. Upvotes
  * If the user is signed in
    * Then they can like or dislike annotations or comments
  * If the user is not signed in:
    * Then clicking on like or dislike will prompt the user to sign in
## Bonus: Search
  * Users can search for songs or bands. 
## Bonus: Music Player
  * At the bottom of a track page will be a music player that plays that particular song. 
  * Users can start or pause at their pleasure. 
## Bonus: User profile page
  * Users profile page that displays their comments and their annotations. 