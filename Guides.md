##Welcome to the Librenote

###Installation

1. Install Node.js using [nvm](https://github.com/creationix/nvm)
2. Install [MongoDB](http://docs.mongodb.org/manual/administration/install-on-linux/)
3. Install [Meteor](https://www.meteor.com/install)

### Starting the server in development mode

1. Create `settings.json` file under `config` directory.
2. Add the GitHub cliendId and secret key in `settings.json` file.
3. Start the server by running `start` script file. It will take care of setting up the environment variable.
4. Never commit your `config/settings.json` in the repo. Check `.gitignore` for more such files.

Here is an example `settings.json` file.

```
{
  "public":{
  },
  "development":{
    "githubClientId": "xxx",
    "githubSecretKey": "yyy"
  },
  "production":{
  }
}


```