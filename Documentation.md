## REST API Documentation
###See the newest api docs [here](http://cse112-goldteam.github.io/web-app/)!
###[Google Doc](https://docs.google.com/document/d/1lFR8qPs1ZAExa0HeGemaesbZ_Lq6bbxEnWeI8zMNFK4/edit?usp=sharing) Version for editing.


Note on Authentication:
All api calls will have businessId and employeeId set like the example below will have access to bid and eid.

```
exports.example = function(req, res) {
   var businessId = req.bid;
   var employeeId = req.eid;
   ...
};
```

The style used to document our app.
## How to document the API
See [apidocjs](http://apidocjs.com/).
To deploy docs on gh-pages use `gulp doc-deploy`

## How to document regular functions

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