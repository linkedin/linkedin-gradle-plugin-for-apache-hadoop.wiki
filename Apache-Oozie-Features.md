#### Table of Contents
* [Apache Oozie Features](#apache-oozie-features)
  * [The .ooziePlugin.json file](#the-ooziepluginjson-file)
  * [oozieCommand Task](#ooziecommand-task)
  * [oozieUpload Task](#oozieupload-task)

#### Apache Oozie Features
The Hadoop Plugin comes with tasks to execute Apache Oozie commands and upload zip artifacts to versioned directories on HDFS.

**Please note** that we are no longer actively using Apache Oozie at LinkedIn. Although the Apache Oozie-related code is covered by unit tests, it is possible that the Apache Oozie tasks may fall into a non-working state.

In addition, instead of providing full documentation for each task, we will refer you to the source code to understand the various options.

##### The `.ooziePlugin.json` file
The Apache Oozie tasks will read configuration information from this file. Run `./gradlew writeOoziePluginJson` to create a default `.ooziePlugin.json` file and then edit this file to provide information about your own Oozie instance.

See (OozieConstants.groovy)[https://github.com/linkedin/linkedin-gradle-plugin-for-apache-hadoop/blob/master/hadoop-plugin/src/main/groovy/com/linkedin/gradle/oozie/OozieConstants.groovy] for more information about the configuration values you should provide.

##### `oozieCommand` Task
This task will execute the Oozie command specified on the command line by `-Pcommand=commandName`.

All of the standard Oozie commands are supported, including `submit`, `run`, `suspend`, `resume`, `start`, `status` and `kill`.

See (OozieCommandTask.groovy)[https://github.com/linkedin/linkedin-gradle-plugin-for-apache-hadoop/blob/master/hadoop-plugin/src/main/groovy/com/linkedin/gradle/oozie/OozieCommandTask.groovy] for more information about using this task.

##### `oozieUpload` Task
This task will upload the zip artifact specified in the `.ooziePlugin.json` file to a versioned directory on HDFS.

See (OozieUploadTask.groovy)[https://github.com/linkedin/linkedin-gradle-plugin-for-apache-hadoop/blob/master/hadoop-plugin/src/main/groovy/com/linkedin/gradle/oozie/OozieUploadTask.groovy] for more information about using this task.
