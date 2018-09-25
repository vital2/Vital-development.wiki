#Vital Operational Guide


*Vital - what is it?*

Vital is an education platform used to design courses and provision infrastructure. Educators use Vital to establish
access controls and apply other operational services within their classes.

Students can register for Vital by creating an account and using course registration codes.

Get started: [https://vital.engineering.nyu.edu/vital]


*How does an admin add to/remove from the repository?*

Developers need to install and configure Postgres and Xen Hypervisor to run Vital locally. Vital modules run on 
Python 2.7+ (?). Developers are granted access to the source code repository via GitHub.
    - branching practices: master / development / feature branches - pull request
    - Navicat license?

After cloning the repository, project dependencies are resolved with requirements.txt

Question: .py files to run locally for modules? 

Operational capabilities: [https://github.com/vital2/virtual_lab/wiki/Vital-commands]


*How does an author include it into his/her course?*

Instructors can create new courses by providing course information.
In the process of adding courses Vital is redeployed:
    - postgres changes must be applied to create new courses or support new OS types
    - VM and network configuration files are created and edited
    - Vital Xen and Vital Front-End are redeployed to implement DB, VM, and Network changes. Course resources are then
      made available.

Question: is there a web interface for instructors?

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


*Vital - what is the architecture?*

Before attempting to understand the Vital platform architecture, it's important to consider the assumptions, service 
goals, and underlying technology infrastructure. The Vital platform aims to provide a customized VPC experience for 
educators and students. The application layer of the Vital platform interfaces with a virtual cluster exposed via 
HA proxy.   

The Vital application architecture can then be described as an MVC service architecture with back-end and front-end 
modules. The back-end module manages state with a postgres instance and interfaces with Xen XMLRPC APIs via HTTP. The 
front-end module exposes views and services to end-users via django web controllers. Vital application modules use a 
messaging queue to synchronize and process transactions.


*How do students use it?*

Vital users can find additional information here: [https://github.com/vital2/virtual_lab/wiki/Vital-User-Guide]

// I did the scapy homework :)
