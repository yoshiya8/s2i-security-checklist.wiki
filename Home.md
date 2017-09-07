# s2i-security-checklist
## Architectural security
* HTTPS to external access points to guarentee identity of site and encrypted client/server communications.
* HTTP external access blocked?
* Turn on authentication and new hardened password for enterprise components (i.e. PostGRES, MongoDB, etc..)
and Did we block external HTTP access
![Monkey](https://en.wikipedia.org/wiki/Japanese_macaque#/media/File:Snow_Monkeys,_Nagano,_Japan.JPG)
## Pipeline security
* GITHUB repo
* Nexus repo
* OpenShift
* Jenkins
## Application security
* Each microservice tested for authentication and access control

