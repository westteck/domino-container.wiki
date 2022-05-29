Welcome to the domino-container wiki!

Working off the HCL git repo I am adding some server setup scripts. Scripts that assume a brand new Debian based server install. I am using Ubuntu 20.04LTS for the first script. 

The script starts by updating and upgrading the system, Then prompts you to add a non-privileged user. It installs tools like ctop to view docker containers, rkhunter, Docker, and Docker-Compose, creates the folder structure for installing the Domino server, creates the notes user and group, copies the authorized_keys file to your non-privileged users .ssh folder, and sets the proper owner and permissions, gives you a few options to get the Domino install files to the server quickly using sftp or dropbox and wget.

more to come using REL and CentOs


