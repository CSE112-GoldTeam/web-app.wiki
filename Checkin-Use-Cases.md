# Checkin Use Cases
These use cases detail the process a patient will go through.

## Checkin Start
**URL:** /offices/:id/checkin

**Wireframe:** <https://projects.invisionapp.com/share/TR220C7KB#/screens/58398056>

**Purpose:** The initial page a patient will see when walking in that will call attention to them so they know the tablet/computer is what they should be interacting with.

**Workflow:**
* Retrieve company info using supplied `:id`
* If no company with that `:id` exists redirect to TODO
* If user clicks "Check In" button redirect to TODO
* If user clicks "I don't have an appointment" redirect to TODO

**Other:** N/A


## Enter Code
**URL:** /offices/:id/entercode

**Wireframe:** <https://projects.invisionapp.com/share/TR220C7KB#/screens/59544558>

**Purpose:** Let user enter their confirmation code (that they got in their appointment email).

**Workflow:**
* Retrieve company info using supplied `:id`
* If no company with that `:id` exists redirect to TODO
* If there is POST data:
    * If an appointment with supplied confirmation code exists redirect to [Appointment Info](#appointment-info) and pass along `_id`
    * Otherwise, show error
* If user clicks "Next" button redirect to [Enter Code](#enter-code)
    * Pass along data in textbox as POST data
* If user clicks "No problem" link redirect to TODO

**Other:** N/A


## No Code
**URL:** /offices/:id/nocode

**Wireframe:** <https://projects.invisionapp.com/share/TR220C7KB#/screens/59786086>

**Purpose:** Let user checkin if they forget their appointment code

**Workflow:**
* Retrieve company info using supplied `:id`
* If no company with that `:id` exists redirect to TODO
* If there is POST data:
    * If an appointment with supplied first name, last name, and DOB exists redirect to [Appointment Info](#appointment-info) and pass along `_id`
    * Otherwise, show error
* If user clicks "Next" button redirect to [No Code](#no-code)
    * Pass along data in form as POST data

**Other:** 
* TODO: We need a way for the user to return to [Enter Code](#enter-code)


## Appointment Info
**URL:** /offices/:id/apptinfo

**Wireframe:** <https://projects.invisionapp.com/share/TR220C7KB#/screens/59786084>

**Purpose:** Verify that the user found is really the patient.

**Workflow:**
* Retrieve company info using supplied `:id`
* If no company with that `:id` exists redirect to TODO
* If there is POST data:
    * If an appointment exists with given POST `_id` then display that data
    * Otherwise, show TODO
* If there is no POST data redirect to TODO
* If user clicks "Not you?" button redirect to TODO
* If user clicks "Next" button redirect to TODO

**Other:** N/A