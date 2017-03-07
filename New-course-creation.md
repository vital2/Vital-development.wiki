Before starting with creating a course, a few things need to known beforehand like the types and number of VMs needed for the course, the number of interfaces to be set up for each VM and the img image files for each VM. Once everything is on the table, we can proceed with the course creation.

**1. adding entries to the database**

The first table in the database that needs to be edited is **vital_course**. Here, create a new entry for the new course and take note of the **course_id** that you have assigned to it.

_The procedure that follows needs to be repeated for each VM that is needed in the course._

After creating a course, the **vital_virtual_machine_type** table needs to be checked. If the type of VM that we need for the course already exists in the table, then we can simply make note of the **type id** and move on to the next step. If this is not the case, then we need to create a new row inside this table and add a png image of the VM icon in the *** folder. 

Once the type id and the course_id are known, we can start editing the **vital_virtual_machine** table. Create a new entry in the table using the above information. Here, make note of the assigned **virtual_machine_id**. 

**2. Creating the conf file**


