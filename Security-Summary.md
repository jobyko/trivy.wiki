## What is Trivy

Its a tools for identifying the vulnerabilities of container images, file system and git repos.<br>
It will also detects configuration issues too.

###  

## Why Trivy

Many of the projects comes with a alternative container/docker file to work on and therefore the docker file scanning is important before working with it.

Also, during development of docker file, it is of great importance that it should be threat free in order to have  a safe execution. For achieve this safe execution the configuration along with the docker image also needs to be checked, Trivy will be addressing these cases.

Apart from the scanning capability, below points also make Trivy as relatively good tool for security.
 
* This project still receiving frequent updates.<br>
* Easy to use/install <br>
* Development done in Go language, which is an easy and user-friendly language hence less effort to update with customized changes.<br>
 
## What all things will be scanned/addressed here:

It will exclusively scan below items for vulnerabilities/misconfiguration,

           1. Docker file

           2. Other config file which is having infrastructure as code eg. Ansible, to identify potential vulnerabilities.

           3. Docker images.

It will list out the CVEs/DS, and possibly list the fix version.


## Plan for setting up Be-Secure

1. Along with Trivy, there will be  one or more other tools will be added in environment so that user will be equipped with multiple container tester tools

2.  Once after cloning the desired project, one can initiate multiple scanning for those project with different tools.
                       