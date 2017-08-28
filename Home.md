# Welcome to the Staging-Messaging-Portal wiki!
## Guide for working on the Staging Management Portal (SMP)

## Get github access from SM
The first step, upon being added to the SMP project, is to have the Staging Manager (currently Stanley Medikonda) add you to the Github project.

Project can be found here:

<github.com/stanleyrevature/Staging-Messaging-Portal> 

You will then also need to be added to the various SMP/Staging channels in the Revature Slack

## Branching design
The branching format that SMP will be using is as follows(Naming format?)
1. Personal/Team/Feature branch
    + Each person/team will clone a new branch off of the master branch to work from
    + This branch will be what you push to (based on feature?)
    + If you believe your code is ready to go into the next stage, you will make a pull request from your branch into the Development branch
2. Development branch
    + The Development branch is going to be where code is initially checked over to make sure that it works and does not interfere with existing code
    + Development will be pushed to a separate server and RDS via Jenkins
        * (URL and accounts for this server are TBD [to be determined])
3. Testing branch
    + The Testing branch is going to be where the code from the Development branch will go to once it passes the initial check
    + This will be the point when the Testing team will go over it and confirm that it can pass anything they throw at it
    + Testing will also be a separate server and RDS
        * (URL and accounts for this server are TBD)
4. Production
    + The Production branch, or the master branch as it is currently labeled, will be where code goes once it passes Testing
    + This will be the point when the application is considered stable and usable for people to begin using
    + Production will also be on a separate server and RDS from Development and Testing
    * Web application will be hosted here:

<ec2-18-220-252-48.us-east-2.compute.amazonaws.com>
 * The RDS will be hosted here:

staging-smp.cvoui7q38caj.us-east-2.rds.amazonaws.com:1521:ORCL 

## Jenkins can be found here:
ec2-52-15-192-46.us-east-2.compute.amazonaws.com/jenkins

Username and password are to be created by the user trying to access it

(Security roles have been setup to prevent anyone from just signing in and doing anything)