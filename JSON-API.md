This has the API v2 Reference. For the Legacy API Reference, check [here](https://github.com/aneesh-neelam/VITacademics/wiki/Legacy-JSON-API). 

The JSON API v2 for VITacademics Backend.

API is to be accessed through post requests to  `vitacademics-rel.herokuapp.com`  
All data is received as JSON.  


###Usage
All requests to the API should be POST requests.

#####Logging In
The user has to first to login through the following request:  

    $ curl --data "regno=<reg-number>&dob=<dob>" https://vitacademics-dev.herokuapp.com/api/v2/<campus>/login
where:

  * <reg-number> is to be replaced with your registration number (case insensitive)  
  * <dob> is to be replaced with date of birth (eg. 12051994)
  * <campus> can have the values (case sensitive):

    * vellore
    * chennai

#####Fetching/Refreshing Data

The data can be fetched (for the first time) or refreshed by the usage of the following request:

    $ curl --data "regno=<reg-number>&dob=<dob>" https://vitacademics-dev.herokuapp.com/api/v2/<campus>/refresh

where the values for <reg-number>,<dob>,<campus> are to be the same as above.

####Token

The token to share the time table with a friend can be obtained by the following:

    $ curl --data "regno=<reg-number>&dob=<dob>" http://vitacademics-dev.herokuapp.com/api/v2/<campus>/token

####Share

The token obtained from above can be used to share time table data who's credentials were used above to generate the token:

    $ curl --data "token=<token>" http://vitacademics-dev.herokuapp.com/api/v2/<campus>/share

Sharing can be done directly through:

    $ curl --data "regno=<reg-number>&dob=<dob>" http://vitacademics-dev.herokuapp.com/api/v2/<campus>/share

This returns the time table of the person who's credentials were given.  

###Return Values

A successful log in returns a JSON like the following:

    {"reg_no":"<reg-number>","dob":"<dob>","campus":"<campus>","status":{"message":"Successful Execution","code":0}}

A successful refresh would return a JSON having the Time Table, Course Data, Attendance, Marks for the user in the format:

    {
        reg_no:<reg-no>,
        dob: <dob>,
        campus: <campus>,
        timetable: {day:[list of class numbers (0s for gaps)]},
        courses: [{ all courses in a list with all details (faculty name, timings, attendance, marks}],
        semster: <semester-type>,
        refreshed: <timestamp>
        withdrawn_courses: []
    }
  
A successful token generation would return the token in a JSON:

    {"reg_no":<reg-number>, "dob":<dob>, "campus":<campus>, "share":{"token":"ABC123","validity":24,"issued":"<timestamp>"},"status":{"message":"Successful Execution","code":0}}

A share request returns the time table in JSON.


Any erroneous response can be checked from the status code returned:

  * 0 : success
  * 11 : session timed out
  * 12 : invalid credentials or error parsing the data
  * 13 : error parsing the captcha
  * 14 : token expired
  * 15 : requested data is not available
  * 50 : the feature is incomplete
  * 89 : VIT servers are down / Connectivity Issue
  * 97 : MongoLab Issue / Connectivity Issue
  * 98 : Down for maintenance
  * 99 : Unforeseen Error

Any issues, bugs or features you would like to be added can be reported [here](https://github.com/aneesh-neelam/VITacademics/issues)