@Kshitij,

First Iteration ->
Let's have a basic sign up for integration. {no email validation UI / no Phone number validation UI}
Similarly a basic login for integration. {email/phone number & password}

Form -
Email Address: anmoldeep0123@gmail.com
Phone Number: 9632538096 {+91} default country code
Password: **********
Confirm Password: *************
Referral Code: KA12345

Sign Up

-----------------------------------------------------------------------------------------------------------------------
Second Iteration ->

Email validator + Phone Number validator { UI & Backend } based On boarding 

-----------------------------------------------------------------------------------------------------------------------
REST API For Login 
/ka/ui/v1/users/login
Request Body:
{
  username: "string",
  password: "string"
}
Response:
{
   "redirectTo":null, 
   "status":"SUCCESS",
   "status_message":""
}
Status Code | Status | Message:
200 OK | SUCCESS | 
-----------------------------------------------------------------------------------------------------------------------
REST API For Register Me 
/ka/ui/v1/users/register
Request Body:
{
    "email":"anmoldeep0123@gmail.com",
    "phnum":"+919632538096",
    "passwd":"hello",
    "ref":"KA1234"
}
Response:
302 Redirect
Status Code | Status | Message:
302 REDIRECT to Location: https://35.187.245.85:8080/#/profile
-----------------------------------------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------------------------------------
-----------------------------------------------------------------------------------------------------------------------

