# Operational Guide

*Vital - what is it?*

Vital is an educational platform used to design courses and provision infrastructure. Educators use Vital to establish
access controls and apply other operational services within their classes.

Students can register for Vital by creating an account and using course registration codes.

[https://vital.engineering.nyu.edu/vital]


*How does an author include it into his/her course?*
Instructors can create new courses by providing course information.
In the process of adding courses Vital is redeployed:
    - postgres changes must be applied to create new courses or support new OS types
    - VM and network configuration files are created and edited
    - Vital Xen and Vital Front-End are redeployed to implement DB, VM, and Network changes. Course resources are then
      made available.





// Question: is there a web interface for instructors?
// TODO - expose API?

    POST https://vital.engineering.nyu.edu/course
        {
          "id": int,
          "name": string,
          "course_number": int,
          "registration_code": int,
          "capacity": int,
          "start_date": string,
          "created_date": string,
          "status": boolean,
          "auto_shutdown_after": int,
          "allow_long_running_vms": boolean
        }


*How do students use it?*

Vital users can find additional information here: [https://github.com/vital2/virtual_lab/wiki/Vital-User-Guide]


*Vital - what is the architecture?*
The Vital platform 


*How does an admin add to/remove from the repository?*
Setup guide
