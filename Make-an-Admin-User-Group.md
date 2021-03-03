Most people using your app aren't going to be `admins`. But you'll probably need at least one to do some special activities that only Admin's can do. This strategy is stolen from [Nader Dabit](https://twitter.com/dabit3) who is an excellent resource around Amplify. The basic philosophy here is to make an array that contains `adminUsers`, which is your special class of users. Then we get the email address off the request, if the email is in the `adminUsers` array, we drop them in the group, otherwise, we leave them be! I add a second user to the group with my root email and a `+test` so that I can have a second test email I can use, for things like Cypress. 

```js
/* eslint-disable-line */ const aws = require('aws-sdk');

exports.handler = async (event, context, callback) => {
  const adminUsers = ["[yourEmailHere]@gmail.com", "[yourEmailHere]+test@gmail.com"]
  const cognitoidentityserviceprovider = new aws.CognitoIdentityServiceProvider({ apiVersion: '2016-04-18' });
  const currentUserEmail = event.request.userAttributes.email;
  const isAdmin = adminUsers.includes(currentUserEmail);

  const groupParams = {
    GroupName: process.env.GROUP,
    UserPoolId: event.userPoolId,
  };

  const addUserParams = {
    GroupName: process.env.GROUP,
    UserPoolId: event.userPoolId,
    Username: event.userName,
  };

  if (isAdmin) {
    try {
      await cognitoidentityserviceprovider.getGroup(groupParams).promise();
    } catch (e) {
      await cognitoidentityserviceprovider.createGroup(groupParams).promise();
    }

    try {
      await cognitoidentityserviceprovider.adminAddUserToGroup(addUserParams).promise();
      callback(null, event);
    } catch (e) {
      callback(e);
    }
  } else {
    // this runs when the user is not in the group
    callback(null, event);
  }
};
```