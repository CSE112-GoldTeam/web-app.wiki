## An Introduction - The Documentation Journey from Tool to Tool.
First off, we always delegate task via our Trello task board. Each individual is assigned a part of the code to document base. 

We actually worked very closely with the Architect team, so closely that the teams were both merged and we often internchanged task. Sometimes architects would help document the app, while some tech writers would join in the design meetings to contribute their ideas.

Our first tool was **Google Docs**, while the Architect team was planning out the API they also wrote some general API documentation. At this point, we had no idea how to design a REST API let alone document it, so the documentation very in depth. It only included some url paths like `/api/business/`

After a while the architect team finalized the system design of the API which was still ever changing, we decided to move the documentation to the **Github Wiki**. There were many cons in using the Github Wiki, if you know anything about github's markdown, theres no way in color the font. This made it horrible to read and distinguish an API method like `GET` `POST` `UPDATE` `DELETE`

## Zero Day Boot Up Plan for Technical Writers
Familiarize yourself with the follow technologies:
* REST API design and documentation
* [ApiDocJS](http://apidocjs.com/) - for automatic documentation generation from inline code
* [gulp](http://gulpjs.com/) for build automation to run documentation libraries and deploy generated docs

***

## REST API Documentation 
**See the newest api docs [LIVE HERE](http://cse112-goldteam.github.io/web-app/)!**

###Auto-generating API Documents and Deployment to gh-pages
See [apidocjs](http://apidocjs.com/).
To deploy docs on gh-pages use `gulp doc-deploy`

```
// Generate API Doc
var gulp = require('gulp'),
    apidoc = require('gulp-apidoc');

gulp.task('apidoc', function(){
          plugins.apidoc.exec({
            src: "routes/api",
            dest: "apidoc/"
          });
});

// Deploy API Docs to gh pages
var deploy = require('gulp-gh-pages');

gulp.task('deploy-gh', function () {
   	var currentdate = new Date();    
	var timeString = currentdate.getDate() + "/"
                + (currentdate.getMonth()+1)  + "/"
                + currentdate.getFullYear() + " @ "
                + currentdate.getHours() + ":"
                + currentdate.getMinutes() + ":"
                + currentdate.getSeconds();
    var options = {
        message :  "Update API Doc --skip-ci"
    };
    return gulp.src('./apidoc/**/*')
        .pipe(plugins.deploy(options));
});

var open = require('gulp-open');

// Open API Docs
gulp.task('apidoc-url', function(){
  var options = {
    url: 'http://cse112-goldteam.github.io/web-app/'
  };
  return gulp.src('./README.md')
  .pipe(plugins.open('', options));
});
gulp.task('doc-deploy', ['apidoc','deploy-gh','apidoc-url']);
```

***

## Documenting Methods

```
/**
 * Takes an HTTP Basic Auth String and returns the username and password parts of it.
 *
 * @param authString The auth string with "Basic " already removed from beginning,
 * @returns {Object|Boolean} An object with fields `email` and `password` or the value `false`
 * indicating that the auth string is not valid.
 */
function decodeAuthString(authString) {
    var buffer = new Buffer(authString, 'base64');
    var s = buffer.toString();

    //Split into 2 parts at the first instance of the : . We know that the first
    //: will be the separator since emails cannot contain ports
    var parts = s.split(':');
    //If it doesn't have two parts it's an error
    if (parts.length < 2) {
        return false;
    }
    var email = parts[0];
    var password = parts.slice(1).join(':');

    return {
        email: email,
        password: password
    };
}
```

***
##Future Goals

Documentation generation for other code besides the REST API using [jsdoc](http://usejsdoc.org/).