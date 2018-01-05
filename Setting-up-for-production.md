# Requirements
- MongoDB server
- NodeJS
- Yarn package manager

# Installing
## Creating a MongoDB server
For simplicity, we're going to use [mLab](https://mlab.com). Though you could [[setup your own MongoDB server|Setting up for development]].

1. Head over to [mLab and create an account](https://mlab.com/signup/) (make sure to verify your email)
2. Click on <kbd>Create new</kbd> in the upper right corner
3. Select <kbd>Sandbox</kbd> and then click <kbd>Continue</kbd><br><br>
![New deployment](https://i.imgur.com/R5F6sd1.png)

## Creating a GitHub oauth application
1. Create a [new GitHub application](https://github.com/settings/applications/new) with the following values:

| Field                      | Value                        |
|----------------------------|------------------------------|
| Application name           | any                          |
| Homepage URL               | any                          |
| Application description    | any                          |
| Authorization callback URL | `https://injectify.samdd.me` |

<img src="https://i.imgur.com/oiuiMhR.png" alt="GitHub Applications page" height="310">

## Setting up the server
1. Clone this repo
2. Copy `server.config.example.js` to `server.config.js` and replace the GitHub `client_id` and `client_secret` values.
<img src="https://i.imgur.com/JId0Wyk.png" alt="GitHub client ID & secret" height="200">
<img src="https://i.imgur.com/cRcES59.png" alt="server.config.js" height="200">

5. Run the following in a terminal at the root of the injectify repo:

```bash
sudo npm i -g yarn
yarn add global pm2
yarn run install-all
yarn run deploy
```
6. Injectify will now be running over at [`http://localhost:3000`](http://localhost:3000)

[![Analytics](https://ga-beacon.appspot.com/UA-85426772-5/Injectify/?pixel)](https://github.com/igrigorik/ga-beacon)