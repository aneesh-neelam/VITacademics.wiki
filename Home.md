**VITacademics** is an app for **managing academics** in **VIT University, Vellore and Chennai campuses**. 

Written using Node.js, this acts as a custom built API for our client applications on Android, iOS, Windows Phone and even this WebApp itself

The VITacademics Backend application extracts data from the official VIT University websites for [Vellore Campus] (https://academics.vit.ac.in/parent/parent_login.asp) and [Chennai Campus] (http://27.251.102.132/parent)

This Backend and WebApp is hosted [here] (http://vitacademics-rel.herokuapp.com/)

**regno=(regno) must be substituted as regno=11BCE0260**

##### API reference for Vellore Campus:
Check out the sample data for previous and current semesters in [this directory] (https://github.com/aneesh-neelam/VITacademics/tree/master/api/sample-data)
* /api/vellore/login/manual?regno=(regno): **Returns the bitmap of the Captcha image**
* /api/vellore/login/submit?regno=(regno)&dob=(dob)&captcha=(captcha): **Submits and logs into [Academics](https://academics.vit.ac.in/parent/parent_login.asp) with the given credentials**
* /api/vellore/login/auto?regno=(regno)&dob=(dob): **Automatically parses and submits Captcha, logging into [Academics](https://academics.vit.ac.in/parent/parent_login.asp) with the given credentials**
* /api/vellore/data/first?regno=(regno)&dob=(dob): **Returns the Timetable, Course data with attendance and marks, and a new Token for sharing Timetable, all in JSON format**
* /api/vellore/data/refresh?regno=(regno)&dob=(dob): **Returns Course data with updated attendance and marks, all in JSON format**
* /api/vellore/friends/regenerate?regno=(regno)&dob=(dob): **Generates and returns a new Token that can be used for sharing Timetable, in JSON format**
* /api/vellore/friends/share?token=(token): **Returns Timetable and basic Course data of the given Token's owner, all in JSON format**
* /api/vellore/friends/share?regno=(regno)&dob=(dob): **Returns Timetable and basic Course data of the given Credentials' owner, all in JSON format**

##### API reference for Chennai Campus:
Check out the sample data for previous and current semesters in [this directory] (https://github.com/aneesh-neelam/VITacademics/tree/master/api/sample-data)
* /api/chennai/login/manual?regno=(regno): **Returns the bitmap of the Captcha image**
* /api/chennai/login/submit?regno=(regno)&dob=(dob)&captcha=(captcha): **Submits and logs into [Academics](http://27.251.102.132/parent) with the given credentials**
* /api/chennai/login/auto?regno=(regno)&dob=(dob): **Automatically parses and submits Captcha, logging into [Academics](http://27.251.102.132/parent) with the given credentials**
* /api/chennai/data/first?regno=(regno)&dob=(dob): **Returns the Timetable, Course data with attendance and marks, and a new Token for sharing Timetable, all in JSON format**
* /api/chennai/data/refresh?regno=(regno)&dob=(dob): **Returns Course data with updated attendance and marks, all in JSON format**
* /api/chennai/friends/regenerate?regno=(regno)&dob=(dob): **Generates and returns a new Token that can be used for sharing Timetable, in JSON format**
* /api/chennai/friends/share?token=(token): **Returns Timetable and basic Course data of the given Token's owner, all in JSON format**
* /api/chennai/friends/share?regno=(regno)&dob=(dob): **Returns Timetable and basic Course data of the given Credentials' owner, all in JSON format**

#### Status
* Scraping and Storing Timetable, Attendance and Marks for Vellore and Chennai campuses in a consolidated JSON format is complete. 
* Sharing Timetable with Friends is complete
* Automated Captcha Parsing is close to completion (See this [branch](https://github.com/aneesh-neelam/VITacademics/tree/captcha-auto))
* Getting Grades is still under development (See this [branch](https://github.com/aneesh-neelam/VITacademics/tree/grades))
* The WebApp is still under development
* The proposed Notice System for classes is not yet implemented