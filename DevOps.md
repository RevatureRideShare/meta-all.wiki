# Overview
The CI/CD pipeline consists of building, testing and analyzing the results through Sonar. Results will be communicated through a slack channel. The build artifacts on the front-end will be hosted on an S3 bucket, and the Java code will be deployed from 'master' branch only. This pipeline is coded with declarative pipeline syntax, it is highly recommended you get some background on its structure.
* [Using a Jenkinsfile](https://jenkins.io/doc/book/pipeline/jenkinsfile/)

# What type of Jenkins pipeline was used?
A multi-branch pipeline was used in order to configure the job configuration by branch. In addition, one can specify to configure jobs to build pull request revisions as well. These options will appear once you choose the Github source in the job configuration. If a certain function needs to be called within the Jenkinsfile, make sure you have the plugin installed. A list of supported plugins are mentioned here:
* [Pipeline Steps Reference](https://jenkins.io/doc/pipeline/steps/) 

# So I've uploaded a new service onto the repo, how do I integrate it into the Pipeline?
You need to add a Jenkinsfile to root directory, so that the EC2's Jenkins will find know to integrate it into the pipeline when it scans the repository. In addition, their have to some properties set up either in the pom.xml or a sonar-project.properties file to specify configuration for Sonar. 
* [Add a New Java](https://docs.google.com/document/d/1M-aeyLsPT-gQrwi2CH0_pv9ZyceyHW_Aqursxf2Lpqo/edit) 

# So I've uploaded a different Angular Project onto the repo, how do I integrate it into the Pipeline?
You need to add a Jenkinsfile to root directory, so that the EC2's Jenkins will find know to integrate it into the pipeline when it scans the repository. In addition, you need to modify the Protractor configuration file (protractor.conf.js), the Karma configuration file (Karma.conf.js), and the package json file (package.json). Moreover, you need to add a Sonar-project.properties file to specify configuration for Sonar.
* [Add a New Angular](https://docs.google.com/document/d/1z_SQjkg7zyGcMFijwnKiJpIiVnc1Yp7mAp7oXHCLCYo/edit#)



