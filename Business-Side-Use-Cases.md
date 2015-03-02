# Business-Side Use Cases
These use cases deal with actions only done by a business.
 
## Business Navbar
**URL:** N/A

**Wireframe:** <https://projects.invisionapp.com/share/TR220C7KB#/screens/58448974>

**Purpose:** The navbar that will be included at the top of business pages

**Workflow:**
* If user clicks "Login" button redirect to [Company Login](#company-login)
* If user clicks "About Us" button redirect to 
* If user clicks "Features" button redirect to
* If user clicks "RoboBetty Logo" redirect to [Landing Page](#landing-page)

**Other:**

## Landing Page
**URL:** /

**Wireframe:** <https://projects.invisionapp.com/share/TR220C7KB#/screens/58448974>

**Purpose:** Give a quick introduction as to what RoboBetty is and convince people to sign up.

**Workflow:**
* If user clicks "Start" button redirect to [Company Registration](#company-registration)
    * (optional) If user entered their company name into textbox pass it along as POST data

**Other:**
* Include [Business Navbar](#business-navbar)


## Company Login
**URL:** /login

**Wireframe:** Not Completed

**Purpose:** Allow a company to log in to RoboBetty

**Workflow:**
* If server detects POST data then:
    * If the supplied email and password are correct then redirect to [Office Configuration](#office-configuration)
    * Otherwise, display errors.
* User fills out email address and password
* User clicks "Login" button and is redirected to [Company Login](#company-login)

**Other:**
* Include [Business Navbar](#business-navbar)


## Company Registration
**URL:** /register

**Wireframe:** <https://projects.invisionapp.com/share/TR220C7KB#/screens/584405524>

**Purpose:** Allow a company to sign up for RoboBetty.

**Workflow:**
* If server detects POST data then:
    * If the data verifies then redirect to 
    * Otherwise, display errors and populate the form fields with the user data to let them fix the errors
* If user entered their company name on the [Landing Page](#landing-page) then fill the company name field with that value
* User fills out rest of the fields:
    * Company Name
    * Full Name
    * Email
    * Phone Number
    * Password
* User clicks "Sign Up" button and is redirected to [Company Registration](#company-registration)

**Other:**
* Include [Business Navbar](#business-navbar)
* If we have extra time let's add in client-side validation as well

## Employee Registration
**Use Case**: Employees are sent an email to activate their account along with a temporary password 

**Brief**: Employees received an email with email address they specified to use in the sign up process. 

**Postconditions**: An email with instructions and temporary password for account activation are provided and sent to employees. 

**Preconditions**: Employees has finished the sign up procedure. 

**Triggers**: Employees submits the sign up application form. 

**General Workflow:**
* The employee submits the sign up application form. 
* The employee receives an email with detailed instructions about the account activation process and a randomly generated temporary password for the user to log in and thus activate the account.


## Office Configuration
**URL:** /config

**Wireframe:** <https://projects.invisionapp.com/share/TR220C7KB#/screens/59524482>

**Purpose:** Allow a company to change their RoboBetty settings

**Workflow:**
* If server detects POST data then:
    * Update the settings in the database
* User modifies settings
* User clicks "Save" button and is redirected to [Office Configuration](#office-configuration)

**Other:** N/A


## Update Company Logo
**Use Case:** Company goes into config page and changes company logo

**Brief:** Business administrator navigates to business configuration page and changes company logo setting to one of the default presets provided by RoboBetty or uploads a personal image file to be used as logo image.

**Preconditions**: N/A

**Postconditions**: Any change to company logo image is saved and updated

**Workflow:**
* Business administrator navigates to business configuration page
* Locate "Change Company Logo" section and:
    * Select one of the default preset images provided by RoboBetty or
    * Choose upload image, select image file from directory, and upload
* Submit


## Customize Forms
**Use Case:** Company can customize forms that the patient fills out

**Brief:** Business administrator navigates to admin dashboard and edits the forms.

**Preconditions**: Must be an administrator

**Postconditions**: Any change to a form is updated. New forms are created.

**Workflow:**
* Business administrator navigates to business configuration page
* Click on "Edit Form" or "New Form"
    * Add, edit, update fields in the form
* Click submit

## Notification to Employee after Client Check-in

**Purpose:** Employee Dashboard gets Updated and Notification is Sent per Employee’s Account Preferences 

**Brief**: Employee is sent an email notifying them the user who has checked in. 

**Postconditions**: Employee receives an email. 

**Preconditions**: Employee has specified the email address that he would prefer to be notified through. 

**Triggers**: The user finishes the check in process. 

**General Workflow**
* The user finishes checking-in. 
* Employee (business owner) received an email notifying them the check-in of a user. 

