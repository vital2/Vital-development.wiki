#Vital Operational Guide


*Vital - what is it?*

Vital is an education platform used to design courses and manage private infrastructure resources. Educators use Vital 
to establish access controls and apply other operational services within their classes.

Students can register for Vital by creating an account and using course registration codes.

Get started: [https://vital.engineering.nyu.edu/vital]


*How does an admin add to/remove from the repository?*

Developers need to install and configure Postgres and Xen Hypervisor to run Vital locally. Vital modules run on 
Python 2.7+ (?). Developers are granted access to the source code repository via GitHub.
    - branching practices: master / feature branches - issue pull request
    - Navicat license?

After cloning the repository, project dependencies are resolved with requirements.txt.

Potential goal: reduce setup to git pull by applying IoC and application profiling.

Question: .py files to run locally for modules? 
Question: separate development environment?

Operational capabilities: [https://github.com/vital2/virtual_lab/wiki/Vital-commands]


*How does an author include it into his/her course?*

Instructors can create new courses by providing course information.
In the process of adding courses Vital is redeployed:
    - postgres changes must be applied to create new courses or support new OS types
    - VM and network configuration files are created and edited
    - Vital Xen and Vital Front-End modules are redeployed with PIV to implement DB, VM, and Network changes. VPC 
      course resources are then made available.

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
educators and students. The application layer of the Vital platform interfaces with a virtual cluster (and physical 
compute, network resources by transitivity) exposed via HA proxy. Vital's course VPCs are presented and managed as 
independent closed systems.  

The Vital application architecture can be described as an MVC service architecture with back-end and front-end modules. 
The back-end module manages state with a postgres instance and interfaces with Xen XMLRPC APIs via HTTP. The front-end 
module exposes views and services to end-users via django web controllers. Vital application modules use a messaging 
queue and process management service to synchronize and execute transactions between one another.

Potential microservices:
    - authentication
    - DB state manager
    - configuration deployment
    - course registration
    - service discovery
    - virtual IaaS
    - networking IaaS
    - logging and monitoring
    

*How do students use it?*

Student users can access their course-specific VPCs after successfully registering for courses and authenticating to 
the Vital platform. Users are then presented web interfaces which enable them to control infrastructure components such 
as routers and virtual images. Vital's UI supports a series of features centered on controlling virtual image state 
(starting, stopping, re-imaging). 
   
Vital users can find additional information here: [https://github.com/vital2/virtual_lab/wiki/Vital-User-Guide]


*What are the development practices?*
    - when do we write tests?
    - when do we create user stories? how do we collect user feedback?
    - when do we do code reviews?
    - how do we mark features as complete and resolve bugs?
    - what is our release cycle and version strategy?
    - how do we deploy?
    - when do we update the knowledge base / how do we make documentation available to our target audiences?
    - when do we host retrospectives and road map meetings to align our goals?
 