## Contents

  * [Plain Java SE Applications](#plain-java-se-applications)
  * [Other Application Types](#other-application-types)
  * [Configurations Other Than `mainClass`](#configurations-other-than-mainclass)


## Plain Java SE Applications

Excelsior JET Gradle plugin is hosted on Maven Central, so you need to add
the plugin dependency to the `buildscript{}` configuration
of your `build.gradle` file first:

```gradle
buildscript {
    ext.jetPluginVersion = '1.3.1'
    repositories {
        mavenCentral()
    }
    dependencies {
        classpath "com.excelsiorjet:excelsior-jet-gradle-plugin:$jetPluginVersion"
    }
}
```

then apply and configure the `excelsiorJet` plugin, using the name of your main class
as the value of the `mainClass` parameter:

```gradle
apply plugin: 'excelsiorJet'
excelsiorJet {
    mainClass = ''
}
```

and use the following command line to build the application:

```
gradlew jetBuild
```

**Note:** The Excelsior JET Gradle plugin requires the Java plugin be applied beforehand: ```apply plugin: 'java'```

## Other Application Types

<sup>\*</sup> For a Tomcat Web application, the `mainClass` parameter is not needed.
Instead, you would need to add the `tomcatHome` parameter pointing
to a *clean* Tomcat installation, a copy of which will be used
for the deployment of your Web application at build time.
See the [Tomcat Web Applications](Tomcat-Web-Applications) section for more details.

A [Spring Boot Application](Spring-Boot-Applications) and
an [Invocation Dynamic Library](Invocation-Dynamic-Libraries) do not need a main class either,
and the main class of a [Windows Service](Windows-Services) application must extend a special class `com.excelsior.service.WinService`
of the [Excelsior JET WinService API](https://github.com/excelsior-oss/excelsior-jet-winservice-api).

## Configurations Other Than `mainClass`

For the complete list of parameters, refer to
the Javadoc of field declarations of the
[ExcelsiorJetExtension](https://github.com/excelsior-oss/excelsior-jet-gradle-plugin/blob/master/src/main/groovy/com/excelsiorjet/gradle/plugin/ExcelsiorJetExtension.groovy) class.
Most of them have default values derived from your `build.gradle` project,
such as the `outputName` parameter specifying the name of the resulting executable.
