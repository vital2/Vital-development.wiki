The register course process starts on the course registration page/home page of the user. All records of courses registered by the user are stored in the vital_registered_course table. The user attempts to register for a new course using the registration code which is unique for every course. The course ID corresponding to the registration code is fetched from the vital_course table. If course ID cannot be fetched then Registration fails (invalid registration code).

On a valid registration code, the vital_registered_course table is queried to check if the user has any record using course_id and user_id. If there any records then the user has already registered for the course.

If there are no records returned then the user has not registered for this course and the course capacity (number of users who can register) for the particular course is checked. If the course capacity limit has not been reached and the course is active then the user is the XENclient() is called to create the bridges, vif's (virtual interfaces), VM configuration files and VM disk image is created. A record is created in the vital_registered_course with the user ID

If the course is inactive or the course capacity has been reached then the registration fails until unless the course capacity is increased or other users deregister from the course.

![flow chart](vital_site/blog-resources/flow_diagram_course_registration_process.png)