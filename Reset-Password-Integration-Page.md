There are three REST API 
1. Reset Request 
2. Verify OTP
3. Reset Password

1. Reset Request | UnAuthenticated 

   PATH : /tb/ui/v1/users/reset

   Request Body : {"email":"anmoldeep0123@gmail.com"}

   Response Body : {"redirectTo":null,"status":"SUCCESS","status_message":"Reset Password Email Sent Succesfully","response":null}


2. Verify OTP

   PATH : /tb/ui/v1/users/verify

   Request Body : {"email":"anmoldeep0123@gmail.com","e_otp":"8rfmtrfe"}

   Response Body : {"redirectTo":null,"status":"SUCCESS","status_message":"Code verified succesfully."}

3. Reset Password

   PATH : /tb/ui/v1/users/passwd

   Request Body : {"email":"anmoldeep0123@gmail.com","pass":"changeme","c_pass":"changeme"}

   Response Body : {"redirectTo":null,"status":"SUCCESS","status_message":"Password updated succesfully."}

Error Messages are Standard