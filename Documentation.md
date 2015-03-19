## Zero Day Boot Up Plan for Technical Writers
Familiarize yourself with the follow technologies:

* [ApiDocJS](http://apidocjs.com/) - for automatic documentation generation from inline code
* [gulp](http://gulpjs.com/) for build automation to run documentation libraries and deploy generated docs

***

## REST API Documentation
See the newest api docs [here](http://cse112-goldteam.github.io/web-app/)!

[Google Doc](https://docs.google.com/document/d/1lFR8qPs1ZAExa0HeGemaesbZ_Lq6bbxEnWeI8zMNFK4/edit?usp=sharing) Version for editing.

***

## Auto-generating API Documents and Deployment to gh-pages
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

###Future Goals

Documentation generation for other code besides the REST API using [jsdoc](http://usejsdoc.org/).
