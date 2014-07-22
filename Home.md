**VITacademics** is an app for **managing academics** in the **Vellore Institute of Technology, Vellore as well as Chennai campus**. 

Written using Node.js, this acts as a custom built API for our client applications on Android, iOS, Windows Phone and even this WebApp itself. 

The VITacademics Backend application extracts data from the official [university website] (https://academics.vit.ac.in/parent/parent_login.asp). 

This Backend and WebApp is hosted [here] (http://vitacademics-rel.herokuapp.com/). 

##### API reference for Vellore Campus:
Check out the sample data for previous and current semesters in [this directory] (https://github.com/aneesh-neelam/VITacademics/tree/master/api/vellore/sample-data/)
* /api/vellore/login/manual?regno=(regno): **Returns the bitmap of the captcha image**
* /api/vellore/login/submit?regno=(regno)&dob=(dob)&captcha=(captcha): **Submits and logs into academics with the given credentials**
* /api/vellore/data/firsttime?regno=(regno): **Returns the Timetable, Course data with attendance and marks in JSON format**
* /api/vellore/data/refresh?regno=(regno): **Returns Course data with attendance and marks in JSON format**

#### Status
* Scraping and Storing Timetable, Attendance and Marks for Vellore campus in a consolidated format is complete
* Automated Captcha Parsing is not yet implemented
* The Backend for the Chennai campus is still under development
* The WebApp is also still under development
* Sharing Timetable with Friends is not yet implemented
* Notice System for classes not yet implemented