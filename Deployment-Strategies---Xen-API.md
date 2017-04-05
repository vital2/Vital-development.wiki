## Fresh install on a new Xen
( P.S - Make sure that xen is installed and best practices like CPU pinning, balooning, etc are taken care of )  
1. Install virtualenv ([virtualenv](https://virtualenv.pypa.io/en/stable/))  
`$ [sudo] pip install virtualenv`  

2. Install virtualenvwrapper ([virtualenvwrapper](https://virtualenvwrapper.readthedocs.io/en/latest/))  
`$ pip install virtualenvwrapper`  
> _**Update .bashrc file with the following entries**_  
> _export WORKON_HOME=$HOME/.virtualenvs_  
> _source /usr/local/bin/virtualenvwrapper.sh_  