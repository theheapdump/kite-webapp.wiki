

1. Configuration 

		--- Add 1 alert  - [{name , loss% , profit% ,*** qty , active/inactive }]
		--- Add multiple alerts [ {name , loss% , profit%} , {}]

POST https://35.187.245.85:8080/tb/ui/v1/actions/cinkalert

Request Body : {"cink_cfg":[{"an":"adee_alert","pp":"1.3","lp":"1.4","qt":1,"act":false},{"an":"adee_alert2","pp":"1.2","lp":"1.4","qt":2,"act":true}]}

Response Body : {"redirectTo":null,"status":"SUCCESS","status_message":"Succesfully Saved 2 alerts","response":{"ca_cfg":[{"an":"adee_alert2","pp":1.2,"lp":1.4,"qt":2,"act":true},{"an":"adee_alert","pp":1.3,"lp":1.4,"qt":1,"act":false}]}}

		--- Update Single Alert - [{name , loss% , profit% ,*** qty}]
		--- Update multiple alerts - [{name , loss% , profit% ,*** qty}]

PUT https://35.187.245.85:8080/tb/ui/v1/actions/cinkalert

Request Body same as POST (add)

Response Body : {
    "redirectTo": null,
    "status": "SUCCESS",
    "status_message": "Succesfully updated 2 alerts.",
    "response": {
        "ca_cfg": [
            {
                "an": "adee_alert",
                "pp": 1.3,
                "lp": 1.4,
                "qt": 100,
                "act": false
            },
            {
                "an": "adee_alert5",
                "pp": 1.2,
                "lp": 1.4,
                "qt": 2,
                "act": true
            }
        ]
    }
}

		--- Delete single Alert [internal_id]
		--- Delete multiple /all alerts [internal_id]

		--- GET ALL Alerts 

GET https://35.187.245.85:8080/tb/ui/v1/actions/cinkalert

Request Output :  {"redirectTo":null,"status":"SUCCESS","status_message":"Found 2 alerts for the customer","response":{"ca_cfg":[{"an":"adee_alert2","pp":1.2,"lp":1.4,"qt":2,"act":true},{"an":"adee_alert","pp":1.3,"lp":1.4,"qt":1,"act":false}]}}

		--- Enable / Disable  one [{internal_id}] SWITCH
		--- Enable / Disable  all [{internal_id}] SWITCH

		--- Get Webhook URL {backend / frontend} + UX 
		--- UI feature {infinite scroll}


														SAVE CANCEL


		-- Add should by default keep trigger disabled (default disabled)


--------------------------------------------------------------------

2. Runtime  + DB 

--------------------------------------------------------------------



https://docs.google.com/presentation/d/1gGAw5P8Z8Gjh5dGgePdaZHegHrlIMS7t/edit#slide=id.p3





