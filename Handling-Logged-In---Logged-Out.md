In GatsbyBrowser we have:
```js
export const onRouteUpdate = (state, page, pages) => {
  Auth.currentAuthenticatedUser()
    .then(user => {
      const userInfo = {
        ...user.attributes,
        username: user.username
      }
      setUser(userInfo)
    })
    .catch(err => {
      window.localStorage.setItem('gatsbyUser', null)
    })
}
```

This is doing some important work for us. Each time the route updates, it runs `Auth.currentAuthenticatedUser()` which is a method on (this class)[https://aws-amplify.github.io/amplify-js/api/classes/authclass.html]. We store the current user in localstorage, now we can in a straightforward manner, check if a user is logged in (`isLoggedIn()`), info about the user (`getCurrentUser()`) or log the user out (`logout()`). These are all held in `utils/auth`