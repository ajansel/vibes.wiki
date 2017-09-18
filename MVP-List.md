## MVP List:
### 1. User Auth: new account creation, login, and guest/demo login
### 2. A production README
### 3. Hosting on Heroku
### 4. Artists, Albums, Songs R (seed data) **SEARCH MUST BE IMPLEMENTED**
  + Seed data is large enough to show given an entire database, the app would function as expected 
  + User can search by song and find that song 
  + User can search by artist and then pick a song by that artist 
  + Does not display lyrics until the song is clicked
### 5. Posts CRUD (highlighting parts)
  + Has a pop up box containing all the lyrics of the song the user clicked
  + User cannot type a custom message in the body of the post 
  + User can highlight a snippet of the lyric and it will update the body of the post with the highlight text
  + User must hit "create post" to officially post it (once created contains edit and delete buttons if the user authored the post and function as expected)
### 6. User Profile & dashboard
  + Each user has their own profile page that other users can visit that shows all of that user's posts 
  + Signed in users have a _dashboard_ where their feed is shown containing all their follower's posts
  + Dashboard has a post creation box 
  + Profile / dashboard pages have the user's profile picture, followers statistics, and a "follow / following" button
### 7. Likes CD
  + Users can like other user's posts (whether they follow them or not) 
  + Users can also unlike previously like posts 
  + The like total updates after like/unlike for a certain post 
  + The like icon renders differently depending on whether you've liked it or not

### Bonus:
  + Comments CUD
  + API Calls
  + Music CRD and play
  + Sharing on social media
