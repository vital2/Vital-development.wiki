# Objective
The aim of this page is to keep track of the different packages installed on each vital VM for the developers and the course instructors to keep track. Originally, this was done using Ansible, but due to consistencies with ansible versions across VM's, the current plan is to move to a different centralized Ansible approach. In the meanwhile, this will be used to track the VM versions and package installation requirements, and updated as things change.

For the list of courses, refer [here](https://github.com/vital2/vital-development/wiki/Courses-Supported-on-Vital)

## Courses and VM requirements

### Distributed Systems
This course has 4 machines. The following packages are installed. The 4 machines have identical Ubuntu versions and package installations. Currently, the course is running. All the 4 machines are running **Ubuntu 18.04** bionic version and MATE desktop.
```
- python3
- build-essential
- golang (1.19)
- Elixir (1.91)
- vim
```

