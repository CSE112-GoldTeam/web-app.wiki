# Office Side
## office/apptinfo
### **Test case 1**
### Description
Click 'Not You' button
### Expected Behavior
Backstep to first step of checkin or alert someone from business side to come assist
### Actual Behavior
Error: Not Found
   at /app/app.js:122:15
   at eval (eval at wrapHandle (/app/node_modules/newrelic/lib/instrumentation/express.js:267:48), <anonymous>:10:19)
   at Layer.handle [as handle_request] (/app/node_modules/express/lib/router/layer.js:82:5)
   at trim_prefix (/app/node_modules/express/lib/router/index.js:302:13)
   at /app/node_modules/express/lib/router/index.js:270:7
   at Function.proto.process_params (/app/node_modules/express/lib/router/index.js:321:12)
   at Function.cls_wrapProcessParams (/app/node_modules/newrelic/lib/instrumentation/express.js:198:29)
   at next (/app/node_modules/express/lib/router/index.js:261:10)
   at cleanup (/app/node_modules/newrelic/lib/instrumentation/express.js:387:12)
   at wrapped (/app/node_modules/newrelic/lib/transaction/tracer/index.js:156:28)
### **Test case 2**
### Description
Click 'Next' button
### Expected Behavior
Proceed to next checkin page.
### Actual Behavior
Proceeds to next checkin page.
### **Suggestion**
None.
### **General Feel**
Looks good.
### **Tested Browsers**
Chrome, Firefox, Safari
## office/checkin
### Test Description
Click Check In button.
### Expected Behavior
Redirect to checkin steps page.
### Actual Behavior
User redirected to checkin steps page.
### Suggestion
None.
### General Feel
Check-in button seems a bit small.
### Tested Browsers
Chrome, Firefox, Safari

## office/customform
### **Test case 1**
### Description
Enter in values on page.
### Expected Behavior
The page will accept normal values, and continue.
### Actual Behavior
The page accepted the values and continued on.
### **Test case 2**
### Description
Click buttons in progress bar to go back.
### Expected Behavior
Goes to page that was clicked on.
### Actual Behavior
The page remains on the same page.
### **Test case 3**
### Description
Enter in numerical values(example numbers for email)
### Expected Behavior
The page will accept values without crashing.
### Actual Behavior
The page accepted the values and continued on.
### **Test case 4**
### Description
Leave fields empty.
### Expected Behavior
Error message is displayed.
### Actual Behavior
Works as expected.
### **Suggestion**
None.
### **General Feel**
Looks good.
### **Tested Browsers**
Chrome, Firefox, Safari


## office/done
### **Test case 1**
### Description
Click 'Not You' button.
### Expected Behavior
Backstep to first step of checkin or alert someone from business side to come assist
### Actual Behavior
### **Test case 2**
### Description
Click 'Next' button
### Expected Behavior
Proceed to next checkin page.
### Actual Behavior
Proceeds to next checkin page.
### **Suggestion**
None.
### **General Feel**
Looks good.
### **Tested Browsers**
Chrome, Firefox, Safari

## office/nocode
### **Test case 1**
### Description
Click 'Not You' button
### Expected Behavior
Backstep to first step of checkin or alert someone from business side to come assist
### Actual Behavior
Error: Not Found
   at /app/app.js:122:15
   at eval (eval at wrapHandle (/app/node_modules/newrelic/lib/instrumentation/express.js:267:48), <anonymous>:10:19)
   at Layer.handle [as handle_request] (/app/node_modules/express/lib/router/layer.js:82:5)
   at trim_prefix (/app/node_modules/express/lib/router/index.js:302:13)
   at /app/node_modules/express/lib/router/index.js:270:7
   at Function.proto.process_params (/app/node_modules/express/lib/router/index.js:321:12)
   at Function.cls_wrapProcessParams (/app/node_modules/newrelic/lib/instrumentation/express.js:198:29)
   at next (/app/node_modules/express/lib/router/index.js:261:10)
   at cleanup (/app/node_modules/newrelic/lib/instrumentation/express.js:387:12)
   at wrapped (/app/node_modules/newrelic/lib/transaction/tracer/index.js:156:28)
### **Test case 2**
### Description
Click 'Next' button
### Expected Behavior
Proceed to next checkin page.
### Actual Behavior
Proceeds to next checkin page.
### **Suggestion**
None.
### **General Feel**
Looks good.
### **Tested Browsers**
Chrome, Firefox, Safari

## office/sign
### **Test case 1**
### Description
Click 'Not You' button
### Expected Behavior
Backstep to first step of checkin or alert someone from business side to come assist
### Actual Behavior
Error: Not Found
   at /app/app.js:122:15
   at eval (eval at wrapHandle (/app/node_modules/newrelic/lib/instrumentation/express.js:267:48), <anonymous>:10:19)
   at Layer.handle [as handle_request] (/app/node_modules/express/lib/router/layer.js:82:5)
   at trim_prefix (/app/node_modules/express/lib/router/index.js:302:13)
   at /app/node_modules/express/lib/router/index.js:270:7
   at Function.proto.process_params (/app/node_modules/express/lib/router/index.js:321:12)
   at Function.cls_wrapProcessParams (/app/node_modules/newrelic/lib/instrumentation/express.js:198:29)
   at next (/app/node_modules/express/lib/router/index.js:261:10)
   at cleanup (/app/node_modules/newrelic/lib/instrumentation/express.js:387:12)
   at wrapped (/app/node_modules/newrelic/lib/transaction/tracer/index.js:156:28)
### **Test case 2**
### Description
Click 'Next' button
### Expected Behavior
Proceed to next checkin page.
### Actual Behavior
Proceeds to next checkin page.
### **Suggestion**
None.
### **General Feel**
Looks good.
### **Tested Browsers**
Chrome, Firefox, Safari

# Business Side