# React Component Hierarchy

## Functional Component Hierarchy
+ `Root`
  + `App`
    + `NavBar`
    + `MainPage`
    + `Footer`

## NavBar
+ `NavBar`
  + Components:
    + `SessionButtonsContainer` + `SessionButtons`
    + `UserSearchContainer` + `UserSearch`
      + State: `session`

**Note:** All other components are rendered inside of `MainPage`

## Posts
+ `DashboardIndexContainer` + `PostIndex`
  + Route: `/#/dashboard`
  + State: `posts`, `users`
  + Components:
      + `PostIndexItem`
        + State: `posts[:id]`, `users[:id]`, `ui`

+ `ProfileIndexContainer` + `PostIndex`
  + Route: `/#/users/:userId`
  + State: `posts`, `users`
  + Components:
    + `PostIndexItem`
      + State: `posts[:id]`, `users[:id]`, `ui`

+ `PostShowContainer` + `PostShow`
  + Route: `/#/chirps/:chirpId`
  + State: `chirps[:id]`, `users[:id]`, `ui`

+ `PostCreatorContainer` + `PostCreator`
  + Route: `/#/posts/new`
  + State:`errors.PostCreator`

## Session
+ `SessionFormContainer` + `SessionForm`
  + Route: `/#/login` and `/#/signup`
  + State: `errors.logIn`, `errors.signIn`

## UsersSearch
+ `UserSearchIndexContainer` + `UserSearchIndex`
  + Route: `/#/`
  + State: `ui`
  + Components:
    + `UserSearchIndexItem`
    + State: none (will be made with separate ajax)

## SongSearch
+ `SongSearchIndexContainer` + `SongSearchIndex`
  + Route: `/#/`
  + State: `ui`
  + Components:
    + `SongSearchIndexItem`
    + State: none (will be made with separate ajax)
