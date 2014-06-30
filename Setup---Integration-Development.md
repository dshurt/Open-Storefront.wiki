**Environment:** Integration/Development 
**Operating System:** CentOS 6.5 (Note: other OS are supported)
**Note:** run as "sudo su" unless noted. 


## General Tools
***
	Install nano
           1. yum install nano

## Platforms
***
**Java**

JDK Versions 7u60, 8u05  (7 is need for Open Am) 64-bit versions (tar.gz)
	http://www.oracle.com/technetwork/java/javase/downloads/index.html
	Install

1 - Download JDKs from Oracle

2 - Move the downloads to the server (home directory)

3 - Extract and move folders

>   mkdir /usr/java  
>   tar -xvf jdk-7u60-linux-x64.tar.gz  
>   tar -xvf jdk-8u5-linux-x64.tar.gz  
>   mv jdk1.7.0_60 /usr/java/  
>   mv jdk1.8.0_05 /usr/java/  
>   chmod 755 -R /usr/java  

4 - Create Links  

>   ln -s /usr/java/jdk1.7.0_60 /usr/java/jdk7  
>   ln -s /usr/java/jdk1.8.0_05 /usr/java/jdk8  
>   ln -s /usr/java/jdk1.8.0_05 /usr/java/latest  

5 - Setup Environment Vars  
(see http://www.cyberciti.biz/faq/linux-unix-set-java_home-path-variable/)  

>    nano /etc/profile  
>    Add to the bottom:  
>     #Java Path  
>     export PATH=$PATH:/usr/java/latest/bin  
>     export JAVA_HOME=/usr/java/latest  
>     Save/Exit then  source /etc/profile  


>   nano /etc/bash.bashrc  
>   Add to the bottom:  
>   #Java Path  
>   export PATH=$PATH:/usr/java/latest/bin  
>   export JAVA_HOME=/usr/java/latest  
>   Save/Exit then  source /etc/bash.bashrc  

6 - Confirm “java –version” it should run  