# Codeship
[ ![Codeship Status for CSE112-GoldTeam/web-app](https://codeship.com/projects/9df65660-88a3-0132-d13f-02ce2f7c7d8a/status?branch=master)](https://codeship.com/projects/59497)

_used for continues integration and deployment of the app to heroku_
* setup so when a developer pushes to a branch, will run gulp automation scripts and deploy to heroku

### Pipeline for Main Application
_the pipeline that will deploy to dev and prod environments_

**Setup Commands**
* ``nvm install 0.10.25`` ``nvm use 0.10.25 `` - used to setup nodejs environment, tells heroku to use this specific version of nodejs
* ``npm install`` - used to install all required plugins from the package.json

**Testing**
* ``gulp test`` - used to run karma jasmine test from the 'test' folder

**Deployment**
_synchronized with guthub develop and master repo, will look for changes then deploy_
* Develop 
    - deploys develop branch to [http://robobetty-dev.herokuapp.com](http://robobetty-dev.herokuapp.com)
    - when setting up to deploy to heroku, make sure you are a collaborator (for robobetty-dev).  Then, add unique heroku api id from heroku. [https://dashboard.heroku.com/account](https://dashboard.heroku.com/account)

* Master
    - deploys master branch to:
[http://robobetty.herokuapp.com](http://robobetty.herokuapp.com) 
[http://ireceptionist.herokuapp.com](http://ireceptionist.herokuapp.com)
    - when setting up to deploy to heroku, make sure you are a collaborator (for robobetty and ireceptionist).  Then, add unique heroku api id from heroku. [https://dashboard.heroku.com/account](https://dashboard.heroku.com/account)

**Environment Variables**
* N/A for deployment

### Pipeline for Deployment
_the pipeline that will deploy to sandbox for deployment team to test_

**Setup Commands**
* ``nvm install 0.10.25`` ``nvm use 0.10.25 `` - used to setup nodejs environment, tells heroku to use this specific version of nodejs
* ``npm install`` - used to install all required plugins from the package.json

**Testing**
* ``gulp test`` - used to run karma jasmine test from the 'test' folder
* ``gulp build`` - used to build code into minified/ uglified code [WIP]

**Deployment**
_synchronized with guthub develop and master repo, will look for changes then deploy_
* Develop 
    - deploys develop branch to [http://cse112-deployment-sandbox.herokuapp.com](http://cse112-deployment-sandbox.herokuapp.com)
    - when setting up to deploy to heroku, make sure you are a collaborator (for cse112-deployment-sandbox).  Then, add unique heroku api id from heroku. [https://dashboard.heroku.com/account](https://dashboard.heroku.com/account)

**Environment Variables**
* N/A for deployment

# Heroku

_where the application is hosted_

###Currently Setup Heroku environments:

**ireceptionist (robobetty)**
* the environment for the production ready code
* the production ready code comes from robobetty-dev once the managers and architects believe it's ready
* has new relic and mongolab addons

**robobetty-dev**
* the environment currently in development
* this code has been confirmed by the managers and where QA will do basic testing before being pushed to production
* has new relic and mongolab addons

**robobetty-test[1,2,3]**
* mainly for developers to check that their code will work before pushing to the development environment 
* has test1, test2, test3 environments for developers to choose which environment to test on
* has mongolab addon

**cse112-deployment-sandbox**
* mainly for deployment team to test deployment scripts on codeship and gulp scripts
* once checked off by the manager, will merge scripts into main develop branch
* has new relic and mongolab addons

### Addons

**Mongolab**
* used to store mongo db

**New Relic**
* used for monitoring the current application in dev and prod environments

# Gulp

_script for automating tasks such as builds and testing_

### Main Commands

``gulp``
* this command starts the application and mongodb for localhost
* this command handles auto refreshing of the webpage if a developer makes a changes to a file

``gulp test``
* this command runs the karma test for the current application

``gulp stage``
* this command deploys the code from your local branch into one of three staging environments [1,2,3], after running unit tests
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



----------------------------------------------------------------------------

* gulp-util - adds functionality for logging and coloring console output. etc.
    - detail wiki - http://browsenpm.org/package/gulp-util
    - gulp command - ``Not needed``


* gulp-clean - clean up the folder that you want to remove for testing purpose
    - detail wiki - http://browsenpm.org/package/gulp-clean
    - gulp command - ``gulp clean``


* gulp-concat - tool that helps to combine multiple javascript files into one file (useful when no function conflicts)
    - detail wiki - https://github.com/wearefractal/gulp-concat
    - gulp command - ``Not needed, combined as “gulp build-concat” with other plugin``


* gulp-uglify - tool to make the file without any line break in order to minimize the file size (improve network transfer).
    - detail wiki - https://github.com/terinjokes/gulp-uglify
    - gulp command - ``Not needed, combined as “gulp build” with other plugin``


* gulp-rename - tool to rename a minified version of file in order to keep both source and result files
    - detail wiki - https://github.com/hparra/gulp-rename
    - gulp command - ``Not needed, combined as “gulp build” with other plugin``


* gulp-minify-css - tool to minify css files in order to minimize the file size (improve network transfer).
    - detail wiki - https://www.npmjs.com/package/gulp-minify-css
    - gulp command - ``Not needed, combined as “gulp build” with other plugin``

* gulp-jshint - tool that helps detect bugs in JavaScript code and helps in error handling
    - detail wiki - https://www.npmjs.com/package/gulp-jshint
    - gulp command - ``Not needed, combined as “gulp build” with other plugin``

* check-pages - plugin that has options to check web application for working links and resources
    - detail wiki - https://www.npmjs.com/package/check-pages
    - gulp command - ``Not needed, runs as dependency for other plugin``


* gulp-load-plugins - tool that helps minify the lines of dependencies and loads the dependencies from the package.json
    - detail wiki - https://www.npmjs.com/package/gulp-load-plugins
    - gulp command - ``Not needed, combined as “gulp build” with other plugin``

* All together (What you actually need to do):
    - ``gulp build`` - create a build folder where holds all the minified version of each file
        - all javascript files from the ``./public/javascripts`` directory will be minified into ``./build``
            - ``example.js`` will become ``example.min.js`` in ``build`` directory
        - all stylesheet files from the ``./public/stylesheets`` directory will be minified into ``./build``
            - ``example.css`` will become ``example.min.css`` in ``build`` directory
    - ``gulp build-concat`` - create a build folder where holds all the concat and minified version of each file
        - same as ``gulp build`` but files will be stored in ``concat`` directory under ``build``
        - all javascript files will become one file called ``vendor.js`` and the minified version ``vendor.min.js``

----------------------------------------------------------------------------


### Helper Commands

``gulp nodemon``
* this helper task starts an application instance which reboots upon detecting any changes in the server-side/front-end javascript code.  Runs simultaneously with the browser-sync task described below.

``gulp browser-sync``
* this helper task watches the front-end HTML/CSS files and refreshes the web-page immediately upon any changes, without restarting the server.

``gulp mongostart``
* this helper method is basically ``mongod --dbpath db``
* NOTE: there are important prerequisites to this command working
    - you must have db folder

``gulp mongoend``
* this helper method is basically ``mongo --eval 'db.shutdownServer()' admin``
* NOTE: there are important prerequisites to this command working
    - you must have db folder

``gulp checkLocal``
* this helper task watches for JavaScript and HTML files changes and checks basic functions and standards

``gulp checkDev``
* this helper task checks development for similar standards as checkLocal

``gulp checkProd``
* this helper task checks production for similar standards as checkLocal