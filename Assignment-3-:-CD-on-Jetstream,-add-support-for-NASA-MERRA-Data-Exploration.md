# **CD on Jetstream, add support for NASA MERRA Data Exploration**
## **Deployed Kubernetes on Jetstream - Exosphere**
* 1 Master node - Jarvis-Master
* 2 Slave nodes - Jarvis-slave1, Jarvis-slave2 
 Referred Documents 
*  https://www.xsede.org/documents/10165/2374841/kubernetes.pdf/3e1f0d0e-9bb4-422b-a0de-d72770931d28
*  https://www.digitalocean.com/community/tutorials/how-to-create-a-kubernetes-cluster-using-kubeadm-on-ubuntu-20-04

## **CICD Setup on XSEDE Jetstream Ubuntu 20.04**
* Jarvis-cd
 Steps to install jenkins:
* https://railskey.wordpress.com/2016/04/21/install-jenkins-on-ubuntu/
* Installed Java
* Installed Jenkins
* Access on jarvis-cd:8080 port
* Setting up Jenkins for Github repo.
* Slave node: https://www.mirantis.com/blog/setting-external-openstack-testing-system-part-2/
* Deployed build on jenkins vm (jarvis-cd) and images are placed in docker repo in (jarvis-master)vm.
## Jenkins Configuration
* Cleaning up the previous build images.
* Building docker images with new build number on jenkins vm.
* Pushing images to jarvis-master and deploy kubernetes.
* We are triggering the jobs jarvis_jenkins (master node) which will trigger the sub jobs jarvis-cd-new (slave node).
  
## Plugin used in Jenkins:
* Parameterized Trigger Plugin
* Git Integration Plugin

CI/CD Architecture:
![image](https://user-images.githubusercontent.com/89654540/162112653-1a55191a-a83b-4555-b8a4-50f3a65927bb.png)



