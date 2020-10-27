UI needs to provide a form to onboard a customer.

Email-ID:
Phone-number:
Password:

1). Register 

This should verify the customer's phone number and email_id. 
Only once this is done, the customer should be able to do any action/use-case on the web-app.

After emailId & phone-number verification -> 

UI needs to provide a profile page where customer needs to provide more information for us to connect to his kite-account.

If customer skips this -> the profile state will be false in the DB. -> He can only do operations on the UI that do not need kite-connection information

************* PENDING : How should the profile information look like ?? Form Elements ??  ************************* 

2). Sign In page ->

Email/Id or Phone Number:
Password:

No Remember me support for this release

Sign in will do an authentication in the backend and once authenticated , a cookie will be generated and sent back to the UI with the SESSIONID. 

This cookie will be further used for any further authentication with the backend.

3). Log out:

This will inactivate the session and set the cookie max age to 0 and the cookie will be automatically thrown out of the browser.

Log out should redirect to a page like this

https://drive.google.com/file/d/17sKTmkMChCjPWRqTMhm31cq9qxHQ3Y-e/view?usp=sharing







COMMENTS:






