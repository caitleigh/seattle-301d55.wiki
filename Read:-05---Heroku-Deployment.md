Steps to deploy

**In terminal (mac) **
brew install heroku/brew/heroku
heroku login - this should open the page to your browser for you to log in 
Make sure you have the prereqs installed properly (node, npm, git) 

### Prepare the app
Clone your repo down to your local 
cd into cloned file 

### Deploy the app 
Create an app on Heroku by typing heroku create into command line 
push it by using command git push heroku master 
To ensure that at lease one instance of the appi s running run - heroku ps:scale web-1

to visit the app at the url type heroku open 

### View logs 
You an view log streams by typing the command line heroku logs --tail






