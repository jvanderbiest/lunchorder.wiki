#Passport.js
Using [PassportJs](http://www.passportjs.org) we will make use of login provider strategies in order to obtain a Bearer token that authenticates the user. After authentication, we will send the Bearer token on each subsequent request to authorize the current user. Because we want to allow the user to authenticate on multiple devices, we store the token in [cache](https://github.com/BryanDonovan/node-cache-manager). This also means that once the server is restarted, the user should re-authenticate. For now that isn't an issue.

#Google
Setting up google Client Id and Client Secret
https://developers.google.com/identity/sign-in/web/devconsole-project
