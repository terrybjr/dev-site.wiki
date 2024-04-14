# The Bones
Most of what I learned about enterprise application development was gleaned from what pre-existed at TRS when I joined them in 2019. After spending a few years working on the company I was essentially given stewardship over the applications structure. I would later copy this structure to several new applications while making my own modifications.

## The Triune EAP application.  
![image](https://github.com/terrybjr/dev-site/assets/44714406/8de74e66-37be-4f7a-90cb-f806ed00d3cc)

This application structure consists of 3 distinct parts. 

First, a WS module that contains everything related to exposing REST services to your client. This module had much more responsibility before I started investigating IBM's Open Liberty enterprise server platform, such as specifications for API documentation using Swagger. Now, because Open Liberty implements an OpenAPI specification, documenting your APIs is as simple as requiring it within the server.xml file. Other things I've used this module for are intercepting the request/response to filter error codes and garbage heading out to the client and unilaterally setting header information (CORS, Cross-Origin Policy) and containing all of our resource classes. It helps enforce a distinction between exposed REST API's and the business logic. 

Second, an EJB module that contains everything business-related. Typically, your REST services will call into this module to perform business functions. Your EJB module will contain packages containing your Data Transfer Objects, entities, infrastructure beans, and Stateless EJBs. I haven't had much experience with stateful beans, and I haven't found a problem I wasn't able to solve without them.

Third, an EAR module. The EAR module is somewhat self-explanatory. There really isn't much going on within this module other than acting as an aggregator that builds all of the modules into a single deployable EAR file. With Open Liberty, however, it has slightly more responsibility. In my case, I must specify the server.xml within the module's src/main/liberty folder for Open Liberty to deploy the application correctly when using Open Liberty's Maven plugin.

## btd-app-ws
![image](https://github.com/terrybjr/dev-site/assets/44714406/0f5e6c10-87de-43e2-83c0-66d8990d27dc)

The minimal enterprise ws project consists of really 4 files. 

### The pom.xml 
Where we have a key dependency upon the EJB project so we can access the business logic. 
```
 <dependency>
            <groupId>com.brianthedeveloper</groupId>
            <artifactId>btd-app-ejb</artifactId>
            <version>${project.version}</version>
            <scope>provided</scope>
</dependency>
```

### The web.xml 
For now this file is mostly empty. But you will eventually use it to define security constraints as well as wire in some request filters. 


### Rest Application (Name doesn't matter)
The requirement is that we have a class that extends "Application" 

### HelloWorld (Any resource will do)
We need a REST API item to test! For me this is it. 
![image](https://github.com/terrybjr/dev-site/assets/44714406/2c52d2ad-ba52-4f7e-9927-ca74e4c11dcd)

Because I'm using open liberty I don't require any additional configuration to utilize a swagger API. It just works out of the box. 
![image](https://github.com/terrybjr/dev-site/assets/44714406/b2f318d5-fc4e-4ea0-9998-9c5c35896d92)

## btd-app-ejb 
![image](https://github.com/terrybjr/dev-site/assets/44714406/bab3158b-80ad-45a7-a00e-604329d6637c)


The EJB project is even simpler. At it's most basic configuration the EJB project consists of a single stateless session bean. 
![image](https://github.com/terrybjr/dev-site/assets/44714406/a7c86d10-c0b2-4127-a7ca-d89943dfd63b)

In this case our business logic simple states Hello!

## btd-app-ear
![image](https://github.com/terrybjr/dev-site/assets/44714406/39362645-6f04-4bd9-938b-9826b36ad13d)

The ear consists of a pom file and the server.xml file for liberty. I won't be doing over the liberty configuration this wiki document as I'm trying to focus on the basic "bones" of an EAP project. 

What is important to note though is the pom file. This module has as dependencies the EJB and WS projects 

![image](https://github.com/terrybjr/dev-site/assets/44714406/99d0485e-8f18-4ef2-b3d0-de890ac3c262)


![image](https://github.com/terrybjr/dev-site/assets/44714406/2bf14a09-6691-40b2-b9a3-a55139864ba4)

Both of these projects get bundled into the ear file. 

This is the bare minimum we need to create a deployable ear file that can go into just about any EAP instance. And in the case of Open Liberty we get the bonus of API documentation. 

![image](https://github.com/terrybjr/dev-site/assets/44714406/d1fdcf5d-2a04-4829-a685-463b7f2d9f57)

