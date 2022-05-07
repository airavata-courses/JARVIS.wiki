# custos deployment
- custos application is built in java. We need to modify various configuration files to build custos specific to our deployment.
- Once the config files are changed we build the custos project using maven which creates various docker images
- All these images are pushed to docker hub to personal account
![image](https://user-images.githubusercontent.com/13479281/167273675-4ddc0be4-24dc-4dc4-b1d8-eaac437aa08e.png)
- Once images are uploaded we deploy the images to the cluster using helm for that we need to have access to cluster master node via ssh
![image](https://user-images.githubusercontent.com/13479281/167273986-ca235405-cc82-4d22-8948-47a9729d6869.png)

