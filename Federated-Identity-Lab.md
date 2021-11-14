# OAuth App creation
* On github go to the settings page and then Developer Settings then Oauth Apps and make a New App
* Create a new app by giving it a name and any other info you want included
* Set homepage url to https://127.0.0.1:5000
* Set callback url to https://127.0.0.1:5000/callback


## Local Install

1. Make a Oauth folder
2. Cd into the Oauth folder
3. Make a source folder
4. Create a creds.json folder that has the following format:
```
{
    "client_id":"(actual client id)",
    "client_secret":"(client secret that you copied somewhere safe)",
    "authorization_base_url":"https://github.com/login/oauth/authorize",
    "token_url":"https://github.com/login/oauth/access_token"
}
```
Next you have to install the python dependencies and the setup a virtual envronment.

```
apt install python3-pip build-essential libffi-dev python3-dev python3-setuptools libssl-dev
apt install python3.8-venv
pip3 install virtualenvwrapper
python3 -m venv venv 
pip3 install wheel
pip3 install wheel
```
Next you run the app finally
```
pip3 install wheel
```
* [[Federated Identity Reflection]]

* [App](https://github.com/BigMike-Champ/Tech_Journal/tree/master/oauth-lab)

