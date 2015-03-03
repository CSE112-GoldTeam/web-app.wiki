# REST API Reference [MOVED]
###See the new api docs [here](http://cse112-goldteam.github.io/cse112-dynamic-rest-documenter/)!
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