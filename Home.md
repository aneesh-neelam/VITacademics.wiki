**VITacademics** is an app for **managing academics** in the **Vellore Institute of Technology, Vellore as well as Chennai campus**. 

Written using Node.js, this acts as a custom built API for our client applications on Android, iOS, Windows Phone and even this WebApp itself. 

The VITacademics Backend application extracts data from the official [university website] (https://academics.vit.ac.in/parent/parent_login.asp). 

This Backend and WebApp is hosted [here] (http://vitacademics-rel.herokuapp.com/). 

##### API reference for Vellore Campus:
Check out the sample data for previous and current semesters in [this directory] (https://github.com/aneesh-neelam/VITacademics/tree/master/api/vellore/sample-data/)
* /api/vellore/login/manual?regno=(regno): **Returns the bitmap of the captcha image**
* /api/vellore/login/submit?regno=(regno)&dob=(dob)&captcha=(captcha): **Submits and logs into academics with the given credentials**
* /api/vellore/login/auto?regno=(regno)&dob=(dob): **Automatically parses and submits captcha, logging into academics with the given credentials**
* /api/vellore/data/first?regno=(regno): **Returns the Timetable, Course data with attendance and marks and a new Token for sharing Timetable, all in JSON format**
* /api/vellore/data/refresh?regno=(regno): **Returns Course data with updated attendance and updated marks in JSON format**
* /api/vellore/friends/regenerate?regno=(regno): **Generates and returns a new token that can be used for sharing timetable**
* /api/vellore/friends/share?token=(token): **Returns timetable and basic course data of the given token's owner**

#### Status
* Scraping and Storing Timetable, Attendance and Marks for Vellore campus in a consolidated format is complete
* Sharing Timetable with Friends is not yet implemented
* Automated Captcha Parsing is currently under development
* The Backend for the Chennai campus is not yet implemented due to the recent unavailability of Chennai campus' Parent Login
* The WebApp is also still under development
* The proposed Notice System for classes is not yet implemented