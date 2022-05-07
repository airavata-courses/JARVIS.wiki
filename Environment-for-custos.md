We have install the following applications which are required for custos to run our master node is running at [skynet.chanikya.dev](https://skynet.chanikya.dev/)

### Before installing all applications we need to create few directories for databases
- /hashicorp/consul
- /bitnami/postgresql
- /bitnami/mysql
we install various PV's to keep data in various databases persistent and all the databases can be assessed by multiple instances of databases

## Applications
- certmanager
- keycloak
![image](https://user-images.githubusercontent.com/13479281/167273090-09986a1e-1bc0-4ea2-a8fd-f6cc93566fd9.png)
![image](https://user-images.githubusercontent.com/13479281/167273196-d2fe5165-644d-44dd-ad33-1815d44c62b1.png)
- consul
- vault
![image](https://user-images.githubusercontent.com/13479281/167273107-a0b99864-0f76-408f-a7d6-e31c9ee88381.png)
![image](https://user-images.githubusercontent.com/13479281/167273167-1108c6dd-86d7-4d74-9472-d9b91c8d4b6e.png)
- mysql
![image](https://user-images.githubusercontent.com/13479281/167273138-992d0479-7ff5-48fa-967a-89b29145e2ce.png)

To install all the applications we have followed documentation from [custos docs](https://cwiki.apache.org/confluence/display/CUSTOS/Custos+Deployment+Architecture+and+Installation+Guide) and various teams documentation
- CloudElves
- scapsulators
- orion