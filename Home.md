# Welcome to the horondi_client_fe wiki!
***
## It is our guide how to start the project:
## Step 1: Clone repository
* `git clone` https://github.com/ita-social-projects/horondi_client_fe.git
* `git checkout development` (checkout to development branch)
* `git checkout -b features` (create your working branch)
## Step 2: Setup packages
* `npm install` (run in terminal to install all dependencies)
## Step 3: Setup environment
* create `.env` file in the root of `horondi-client-fe` folder and paste in it the whole content from `.env.example` file.
* Change next values in “.env” file**:
> 1. `REACT_APP_GOOGLE_CLIENT_ID`=Pass here your own google API key!
## Step 4: Run project
* `npm start` (run in terminal to run our project)**
***
**-_make sure your database is up and running_
***
### **How to get REACT_APP_GOOGLE_CLIENT_ID:
> 1. Sign-in to google developers console [website](https://console.developers.google.com/)
> 2. Go to settings page:
> 3. Push “Select a project” button and than “NEW PROJECT” button 
> 4. Fill “Project name” and push “Create” button
> 5. Goto OAuth setting page “OAuth consent screen”
> 6. Create new OAuth in your new project
> 7. In the next `Edit app registration` screen, fill requirement fields
> 8. At the next `Scopes` stage just push `SAVE AND CONTINUE` button
> 9. Add next `Test users` stage add users, that allows to login to app.
> 10. Push button  `+ ADD USERS`  and fill emails that allows to login to the app.
> 11. Copy `Your Client ID` value and paste it to `.env` file as value of `REACT_APP_GOOGLE_CLIENT_ID`