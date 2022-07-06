# New account creation:

## Create
* As a potential user, I can complete the sign up form so that I can have an account with Island Tour.

**Acceptance Criteria**

* If valid data has been entered in the form, the account is created and a session is created
* The new user is redirected to Home page.
* If invalid data has been entered, the form re-renders with the entered data and displays the appropriate error messages

## Read
* As a potential user, I can navigate to the sign up modal so that I can see the account creation form

**Acceptance Criteria**
* The home page should have a sign up button that opens the sign-up modal
* The sign up page should have a title of 'Create Account'
* The new account sign up form should have inputs for name, email, password, confirm password, and a create account button
* The sign up page should have a link to the sign in page if the potential user already has an account.


***

# Account login:

## Create
* As a user, I want to log in to my account so I can have full access to the Island Tour website

**Acceptance Criteria**
* If valid data has been entered in the form, the user is logged in and a session is created
* The user is redirected to Home Page.
* If invalid data has been entered, the form re-renders with the entered data and displays the appropriate error messages

## Read
* As a user, I want to navigate to the log in page so that I can log in to my account.

**Acceptance Criteria**

* The home page should have a log in button that opens the login form page
* The log in form should have inputs for email, password, and a Log in button
* The log in page should have a link to the sign up page if the user does not have an account


***

# Demo login:
* As a potential user, I want to demo the site so I can see if I would like an account with Island Tour.

## Create
**Acceptance Criteria**

* When the potential user clicks on the Demo User button, they are logged in with default credentials and a session is created

## Read
**Acceptance Criteria**

* The home page should have a Demo User button


***

# Create a new Resort:
## Create
* As a logged in user I can add a Resort so that I can contribute to the site and share my Resorts with other users.

**Acceptance Criteria**
* There should be a button that will take me to a form for creating a new Resort entry
* The form should clearly indicate what information is necessary
* If the form is submitted with invalid data, the form should re-render with error messages
* If the form is submitted correctly I should be redirected to the Resorts page

## Update
* As a logged in user I can edit a Resort I have added to the database so that current information about the Resort is up to date

**Acceptance Criteria**
* There should be a button that will take me to a form for editing a Resort entry
* The form should have the same fields available as creating a new Resort entry
* There should be a button on the form to cancel without making changes that will redirect to the Resorts page.
* If the form is submitted with invalid data, the form should re-render with error messages
* If the form is submitted correctly I should be redirected to the Resorts page


***

# Post a Resort review:

## Create
* As a logged in user I can leave a review of a Resort on the site so that others have my thoughts of the Resorts available to them

**Acceptance Criteria**
* There should be a 'Leave a Review' button available to me only as a logged in user

## Update
* As a logged in user I can edit my review of a Resort so that it can more accurately relay my current thoughts on a Resort

**Acceptance Criteria**
* There should be an edit button associated with only reviews I have written
* If I click on the edit button I should be taken to a form in which to edit my review
* When I save my edit the new review the Resorts page will show my new review of the Resort upon refresh

## Delete
* As a logged in user I can delete my review of a Resort so that it is no longer available to anyone if I have changed my mind.

**Acceptance Criteria**
* There should be a delete button associated with only reviews I have written
* If I click on the delete button I should receive a message asking if I am sure I want to delete my review
* If I confirm deletion my review should be removed from the Resorts page without redirecting the page


***

# Booking for the Resort:

## Create
* As a logged in user I can book a stay for a Resort on the site 

**Acceptance Criteria**
* There should be a 'Book a Resort' button available to me only as a logged in user

## Update
* As a logged in user I can edit my booking for a Resort according to my convience.

**Acceptance Criteria**
* There should be an edit button associated with only bookings I have made
* If I click on the edit button I should be taken to a form in which to edit my booking
* When I save my edit the new booking the Bookings page will show my new booking info for the Resort upon refresh

## Delete
* As a logged in user I can delete my bookings for a Resort if I have changed my mind.

**Acceptance Criteria**
* There should be a delete button associated with only bookings I have created
* If I click on the delete button I should receive a message asking if I am sure I want to delete my booking
* If I confirm deletion, my booking should be removed from the Bookings page.


***


# Search for a Resort:

## Read
* As a user I can enter in a name of a Resort to be taken to that Resort page so I can see it's related information

**Acceptance Criteria**
* There should be a search bar available to me on the Resorts page with an associated submit button
* When the submit button is pressed, if the Resort name in the search bar is valid it should take me to that Resorts page.
* If the Resort name is not valid I should get an error message that alerts me the park is not found




