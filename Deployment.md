# Codeship

# Heroku

# Gulp

### Main Commands

``gulp``
* 

``gulp test``
* 

``gulp stage``
* this command deploys the code from your local branch into one of three staging environments [1,2,3]
* this command takes an optional `--test stage_number_here` flag from which a specific environment can be deployed.  With no arguments this command will always default to the first staging environment. 
* NOTE: there are important prerequisites to this command working.  
    - you must run `heroku login` and be authenticated first
    - you must be authenticated within git and be able to push without manually entering username/password
    - you must have committed your code first
    - you must be in your application root directory

``gulp mongodump``
* 

``gulp mongorestore``
* 

### Helper Commands