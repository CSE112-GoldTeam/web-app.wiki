# Business Side

## business/addemployees
### **Test case 1**
### Description
Attempt to upload single email.
### Expected Behavior
Upload single email.
### Actual Behavior
Worked fine.
### **Test case 2**
### Description
Attempt to click Dashboard from Employees.
### Expected Behavior
Go to dashboard.
### Actual Behavior
Site crashed (first time). Subsequent times, was sent to landing page.
### **Test case 3**
### Description
Attempted to add an Employee already registered.
### Expected Behavior
Error message of some sorts; disallow this behavior.
### Actual Behavior
Allowed to add to the list of Employees To Be Registered.
### **Test case 4**
### Description
Add only an email to the list in the name column.
### Expected Behavior
Flag with an error message.
### Actual Behavior
Allowed to add to the list of employees to be registered with email as the name, and no associated email..
### **Test case 5**
### Description
Add multiple emails.
### Expected Behavior
Add the employee and their emails.
### Actual Behavior
Worked fine.
### **Test case 6**
### Description
Add only an email, with no name.
### Expected Behavior
Flag as an error, emails should be grouped with a name.
### Actual Behavior
Added to the list, with no name in the field.
### **Test case 7**
### Description
Add numbers to the list of employees.
### Expected Behavior
Flag as an error, for either name (was a number), or email (was only a number).
### Actual Behavior
Added to the list, with numbers on both fields.
### **Test case 8**
### Description
No ability to delete employees to be registered.
### Expected Behavior
None.
### Actual Behavior
None.
### **Test case 9**
### Description
No ability to edit.
### Expected Behavior
None.
### Actual Behavior
None.
### **Test case 10**
### Description
Attempted to click CompanyName from Employees.
### Expected Behavior
EIther refresh page, go nowhere, or click to somewhere else.
### Actual Behavior
Returned error not found script.

## business/dashboard
### **Test case 1**
### Description
Navigating to the dashboard.
### Expected Behavior
Dashboard page is loaded.
### Actual Behavior
[WORKING]
### **Test case 2**
### Description
Current date and time.
### Expected Behavior
Displays current date and updates current time.
### Actual Behavior
[WORKING]

### **Test case 3**
### Description
Navigate to Employees from Dashboard.
### Expected Behavior
Loads the add employees page.
### Actual Behavior
Returns to landing page.

### **Test case 4**
### Description
Navigate to Settings from Dashboard.
### Expected Behavior
Loads the settings page (default customize tab).
### Actual Behavior
[WORKING]
### **Test case 5**
### Description
Click on Company Name from Dashboard.
### Expected Behavior
Navigates to company config page.
### Actual Behavior
Nothing happens.
### **Test case 6**
### Description
Click on iReceptionist from Dashboard.
### Expected Behavior
Return to landing page.
### Actual Behavior
Reloads Dashboard page.

## business/formbuilder
### **Test case 1**
### Description
Make a drop field, delete it, then make a new drop field afterwards.
### Expected Behavior
Create a clean drop form separate from the prior deleted one.
### Actual Behavior
Retains the options from prior drop menu.
### **Test case 2**
### Description
Make a drop field, delete it, then make a new drop field afterwards while clearing options.
### Expected Behavior
Create a clean drop field separate from the prior deleted one.
### Actual Behavior
Retains the options from prior drop menu.
### **Test case 3**
### Description
Check 'Prevent this page from creating additonal dialogs'. Ability to check occurs after first dialog box.
### Expected Behavior
Unsure; this ability to check shouldn't show up.
### Actual Behavior
Makes user unable to delete fields or submit form, as dialog to hit Yes or No does not appear.
### **Test case 4**
### Description
Ability to go back to Manage Forms page.
### Expected Behavior
None.
### Actual Behavior
None.
### **Test case 5**
### Description
Click edit form after submitting from Manage Forms page.
### Expected Behavior
To show form that has been submitted, and be able to edit.
### Actual Behavior
Forms not being saved after submission or edits.
### **Test case 6**
### Description
Stretch page with more fields than it can handle.
### Expected Behavior
Scrollable page listing all the fields as regular.
### Actual Behavior
Form Preview in upper left scrolls as well. Intended? 

### **Test case 7**
### Description
Change one or more text fields to drop field(s) after making one with options.
### Expected Behavior
No influence on the other drop boxes.
### Actual Behavior
Causes drop fields already in creation to scroll down an option; if reaching the end of options, overflows and adds the options to the next drop box while deleting all from its original.

### **Test case 8**
### Description
Change a drop field to a text field back to drop field.
### Expected Behavior
A completely new, clean drop field.
### Actual Behavior
Retains previous options of old drop field.
### **Test case 9**
### Description
Delete options from drop fields. then make add OR delete a new field OR turn a drop field to a text field.
### Expected Behavior
For deleted options to remain deleted.
### Actual Behavior
All deleted options return to their drop fields.
### **Test case 10**
### Description
Delete a drop field while other drop fields are active.
### Expected Behavior
Delete only that drop field and its options.
### Actual Behavior
If drop field is above another drop field(s), then options from the deleted field are moved to the drop field that was underneath it, and continues in a chain throughout the whole list for all drop fields.
## business/landing
### **Test case 1**
### Description
### Expected Behavior
### Actual Behavior
### **Suggestion**
### **General Feel**
### **Tested Browsers**

## business/login
### **Test case 1**
### Description
### Expected Behavior
### Actual Behavior
### **Suggestion**
### **General Feel**
### **Tested Browsers**

## business/register
### **Test case 1**
### Description
### Expected Behavior
### Actual Behavior
### **Suggestion**
### **General Feel**
### **Tested Browsers**

## business/registeremployees
### **Test case 1**
### Description
### Expected Behavior
### Actual Behavior
### **Suggestion**
### **General Feel**
### **Tested Browsers**

## business/viewform
### **Test case 1**
### Description
### Expected Behavior
### Actual Behavior
### **Suggestion**
### **General Feel**
### **Tested Browsers**