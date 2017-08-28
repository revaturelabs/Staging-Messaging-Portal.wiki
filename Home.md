# Welcome to the Staging-Messaging-Portal wiki!
## Guide for working on the Staging Management Portal (SMP)

## Get github access from SM
The first step, upon being added to the SMP project, is to have the Staging Manager (currently Stanley Medikonda) add you to the Github project.

Project can be found here:

<github.com/stanleyrevature/Staging-Messaging-Portal> 

You will then also need to be added to the various SMP/Staging channels in the Revature Slack

## Branching design
The branching format that SMP will be using is as follows(Naming format?)
1 Personal/Team/Feature branch
    + Each person/team will clone a new branch off of the master branch to work from
    + This branch will be what you push to (based on feature?)
    + If you believe your code is ready to go into the next stage, you will make a pull request from your branch into the Development branch
2 Development branch
    + The Development branch is going to be where code is initially checked over to make sure that it works and does not interfere with existing code
    + Development will be pushed to a separate server and RDS via Jenkins
        * (URL and accounts for this server are TBD [to be determined])
3 Testing branch
    + The Testing branch is going to be where the code from the Development branch will go to once it passes the initial check
    + This will be the point when the Testing team will go over it and confirm that it can pass anything they throw at it
    + Testing will also be a separate server and RDS
        * (URL and accounts for this server are TBD)
4 Production
    + The Production branch, or the master branch as it is currently labeled, will be where code goes once it passes Testing
    + This will be the point when the application is considered stable and usable for people to begin using
    + Production will also be on a separate server and RDS from Development and Testing
    * Web application will be hosted here:

<ec2-18-220-252-48.us-east-2.compute.amazonaws.com>
 * The RDS will be hosted here:

staging-smp.cvoui7q38caj.us-east-2.rds.amazonaws.com:1521:ORCL 

## Jenkins can be found here:
<ec2-52-15-192-46.us-east-2.compute.amazonaws.com>

Username and password are to be created by the user trying to access it

(Security roles have been setup to prevent anyone from just signing in and doing anything)

## Setup guide for the EC2’s
### Setup for the EC2’s are as follows:
-Upon logging into the server, run sudo yum update
-Download maven-3.5.0.tar.gz and java-8-jdk.rpm
-Send both of those files over to the EC2’s
-Either through PSFTP or other means
-`rpm -i jdk-8-jdk.rpm`
-`tar xvf maven-3.5.0.tar.gz`
-`sudo mkdir /usr/local/apache-maven`
-`sudo mv apache-maven-3.5.0/* /usr/local/apache-maven/`
-`sudo vim ~/.bashrc`
-Paste this in:
>export M2_HOME=/usr/local/apache-maven/

>export M2=$M2_HOME/bin

>export PATH=$M2:$PATH

-`source ~/.bashrc`
-`yum install git`
-`tar xvf apache-tomcat-9.tar.gz`
-`vim apache-tomcat-9/conf/tomcat-users.xml`
-Add the following:
><role rolename="manager-gui"/>
><role rolename="manager-script"/>
><role rolename="admin-gui"/>
><user username="tomcat" password="" roles="manager-gui,admin-gui"/>
><user username="jenkins" password="" roles="manager-script"/>
-`cd apache-tomcat-9/webapps/host-manager/META-INF/`
-`vim context.xml`
-Comment out the Valve tag
-`cd ~`
-`cd apache-tomcat-9/conf/Catalina/localhost/`
-`vim manager.xml`
-Add:
><Context privileged="true" antiResourceLocking="false" docBase="${catalina.home}/webapps/manager">
><Valve className="org.apache.catalina.valves.RemoteAddrValve" allow="^.*$" />
></Context>
-`ln -s apache-tomcat-9/bin/catalina.sh tomcat`
-`sudo ./tomcat start/stop`
-`sudo ssh-keygen`
-Keys can be found under /root/.ssh/authorized_keys

## Jenkins setup
-This can be found under the DevOps folder in the Jenkins file
