# React Component Hierarchy

## Functional Component Hierarchy
+ `Root`
  + `App`
    + `NavBar`
    + `MainPage`
    + `Footer`

## NavBar
  + `UserSearchContainer`
    + `UserSearchIndex`
      + `UserSearchIndexItem`
        + State: none (will be made with separate ajax)
      + State: `ui`
  + `SessionButtonsContainer` 
    + `SessionButtons`
    + State: `session`
  + State: `session`, `ui`

**Note:** All other components are rendered inside of `MainPage`

## Homepage 
+ `HomepageContainer`
  + Route: `/#/`
  + State: `users`, `ui`

## Dashboard
  + DashboardIndexContainer
    + `Widget`
      + State: `users[:id]`, `ui`
    + `SongSearchIndexContainer`
      + `SongSearchIndex`
        + `SongSearchIndexItem`
          + State: none (will be made with separate ajax)
    + `PostIndex`
      + `PostIndexItem`
        + State: `posts[:id]`, `users[:id]`, `ui`
      + State: `posts`
  + Route: `/#/dashboard`
  + State: `posts`, `users`, `ui`

## Profile 
  + ProfileIndexContainer
    + `Widget`
      + State: `users[:id]`, `ui`
    + `SongSearchIndexContainer`
      + `SongSearchIndex`
        + `SongSearchIndexItem`
          + State: none (will be made with separate ajax)
    + `PostIndex`
      + `PostIndexItem`
        + State: `posts[:id]`, `users[:id]`, `ui`
      + State: `posts`
  + Route: `/#/users/:userId`
  + State: `posts`, `users`

## Show 
+ `PostShowContainer`
  + `PostShow`
  + Route: `/#/posts/:postId`
  + State: `posts[:id]`, `users[:id]`, `ui`

## Creator 
+ `PostCreatorContainer`
  + `PostCreator`
  + Route: `/#/posts/new`
  + State:`errors.PostCreator`

## Session
+ `SessionFormContainer` 
  + `SessionForm`
  + Route: `/#/login` and `/#/signup`
  + State: `errors.logIn`, `errors.signIn`