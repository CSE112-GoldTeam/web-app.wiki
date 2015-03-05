# Codeship

# Heroku

###Currently Setup Heroku environments:

**ireceptionist (robobetty)**
* the environment for the production ready code
* the production ready code comes from robobetty-dev once the managers and architects believe it's ready
* has new relic (monitoring) and mongolab addons

**robobetty-dev**
* the environment currently in development
* this code has been confirmed by the managers and where QA will do basic testing before being pushed to production
* has new relic (monitoring) and mongolab addons

**robobetty-test[1,2,3]**
* 

**cse112-deployment-sandbox**
* 

# Gulp

### Main Commands

``gulp``
* this command starts the application and mongodb for localhost
* this command handles auto refreshing of the webpage if a developer makes a changes to a file

``gulp test``
* this command runs the karma test for the current application

``gulp stage``
* this command deploys the code from your local branch into one of three staging environments [1,2,3]
* this command takes an optional `--test stage_number_here` flag from which a specific environment can be deployed.  With no arguments this command will always default to the first staging environment. 
* NOTE: there are important prerequisites to this command working 
    - you must run `heroku login` and be authenticated first
    - you must be authenticated within git and be able to push without manually entering username/password
    - you must have committed your code first
    - you must be in your application root directory

``gulp mongodump``
* this command backups the current local mongodb database in a dump folder
* NOTE: there are important prerequisites to this command working
    - you must have mongodb currently running (``gulp`` does meet prereq. since db is auto started)

``gulp mongorestore``
* this command restores the current local mongodb database from the dump folder
* NOTE: there are important prerequisites to this command working
    - you must have mongodb currently running (``gulp`` does meet prereq. since db is auto started)

### Helper Commands

``gulp nodemon``
* this helper command is basically ``npm start``.  Once completed, starts browser-sync.

``gulp browser-sync``
* this helper method handles the auto refresh for the webpage on localhost

``gulp mongostart``
* this helper method is basically ``mongod --dbpath db``
* NOTE: there are important prerequisites to this command working
    - you must have db folder

``gulp mongoend``
* this helper method is basically ``mongo --eval 'db.shutdownServer()' admin``
* NOTE: there are important prerequisites to this command working
    - you must have db folder