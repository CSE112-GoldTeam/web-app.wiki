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
- For default form fields like email and name have error checking.(examle make sure the email format is correct.)
- No way to go back to the previous page with out clicking the back button.
- When a field is left black it should say which one.
- It should highlight the incorrect field in red after you return.
- There is no way to go back after the error page is displayed besides the browser back button.

### **General Feel**
- The feel of drop down menus is off. Usually they actually drop down but here it is a pop up. (CHROME)
- The step 5 Checked In option is never highlighted and looks out of place.

### **Tested Browsers**
Chrome, Firefox, Safari

## office/done
### **Test case 1**
### Description
Finish checkin process
### Expected Behavior
The done page will be displayed.
### Actual Behavior
Done page is displayed.
### **Test case 2**
### Description
Check coming from another page besides the previous.
### Expected Behavior
The done page should not be displayed.
### Actual Behavior
The done page is displayed.
### **Suggestion**
- Should make sure you are coming from the previous page.
- Make sure all pages are complete.

### **General Feel**
Looks great.
### **Tested Browsers**
Chrome, Firefox, Safari

## office/nocode
### **Test case 1**
### Description
Enter in known working identification values.
### Expected Behavior
The page will accept values, and continue.
### Actual Behavior
The page accepted the values and continued on.
### **Test case 2**
### Description
Enter in random identification values.
### Expected Behavior
The page will reject the values and display an error message.
### Actual Behavior
The page rejected the values and displayed 'No appointment found'.
### **Test case 3**
### Description
Enter in unexpected values, nonstandard names, malformed date.
### Expected Behavior
The page will prompt for valid input.
### Actual Behavior
Queries for the appointment will still be made with given input...except for the date, which seems to be checked by seeing if there are at least 8 characters and two '/'
### **Test case 4**
### Description
Press Next without entering in all fields.
### Expected Behavior
Prompt for required fields (all of them)
### Actual Behavior
The page will prompt for whatever fields are empty.
### **Suggestion**
Use a jquery datepicker for the date field.
### **General Feel**
Form fields are very large
### **Tested Browsers**
Chrome, Firefox, Safari

## office/sign
### **Test case 1**
### Description
Enter in normal name.
### Expected Behavior
The name typed is converted to cursive.
### Actual Behavior
Worked as expected.
### **Test case 2**
### Description
Enter in non normal name.
### Expected Behavior
An error should be made saying that its not valid.
### Actual Behavior
Just converts the value to cursive.
### **Test case 3**
### Description
Enter no input.
### Expected Behavior
Error pops up warning of no input.
### Actual Behavior
Works as expected.
### **Suggestion**
Needs a back button, after clicking the .
### **General Feel**
The size of the submit button is different then the input field. Makes it feel weird.
### **Tested Browsers**
Chrome, Firefox, Safari

# Business Side

## office/done
### **Test case 1**
### Description
### Expected Behavior
### Actual Behavior
### **Suggestion**
### **General Feel**
### **Tested Browsers**

## office/done
### **Test case 1**
### Description
### Expected Behavior
### Actual Behavior
### **Suggestion**
### **General Feel**
### **Tested Browsers**

## office/done
### **Test case 1**
### Description
### Expected Behavior
### Actual Behavior
### **Suggestion**
### **General Feel**
### **Tested Browsers**

## office/done
### **Test case 1**
### Description
### Expected Behavior
### Actual Behavior
### **Suggestion**
### **General Feel**
### **Tested Browsers**

## office/done
### **Test case 1**
### Description
### Expected Behavior
### Actual Behavior
### **Suggestion**
### **General Feel**
### **Tested Browsers**

## office/done
### **Test case 1**
### Description
### Expected Behavior
### Actual Behavior
### **Suggestion**
### **General Feel**
### **Tested Browsers**

## office/done
### **Test case 1**
### Description
### Expected Behavior
### Actual Behavior
### **Suggestion**
### **General Feel**
### **Tested Browsers**

## office/done
### **Test case 1**
### Description
### Expected Behavior
### Actual Behavior
### **Suggestion**
### **General Feel**
### **Tested Browsers**