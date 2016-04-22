## RAML Documentation for Web Contracts!

***

### 1. Introduction

RESTful API Modeling Language (RAML) is a YAML-based language for describing RESTful APIs. It provides all the information necessary to describe RESTful or practically-RESTful APIs.

  * RAML helps in identifying & listing down the requirement's of a Restful API before its actually developed.
  * It provides a clear-cut contract between the client's who use the API and the Server who exposes them.
  * It also helps in documenting the changes that occur to the contract.
  * Provides support for parallel development between client & server as the dependency on server will be removed.
     + Based on the RAML contract provided, at the client side:
       - Know's the response that server would provide (By using the schema and example section's). This can be modified by the client to check for different test cases.
       - Enables client to Mock the service call and continue with their development without waiting for the actual service from Server end.
       - Provides a clear picture of the parameter's that the server is expecting, along with the pattern of what those parameter's need to be.
       - Once the development is completed, all that needs to be tested is Integration as individual components have already been tested for different test cases.
     + Based on the RAML contract provided, at the server side:
       - It supports a way to check if components from other existing service can be re-used or not. By just going over existing schema/trait/resource types.
       - If the structure of the API is being modified after release, we can easily identify which all services use similar structures and take call if they need to be re-visited as well or not.

 
  * To begin writing a RAML file, the following tutorial links can be of use.
     + [RAML For Beginners](http://raml.org/developers/raml-100-tutorial)
     + [Advanced RAML Concepts](http://raml.org/developers/raml-200-tutorial)    

  
  * There are many RAML Editors available online. Few of the popular one's are.
     + [ATOM - API Workbench](https://atom.io/packages/api-workbench) (Recommended)
     + [Mulesoft API Designer - An Online Editor](https://www.mulesoft.com/platform/api/api-designer)
     + [Restlet - Online Editor](https://studio.restlet.com/apis/local)


  * [Entire List of tools available for RAML](http://raml.org/projects/projects)  
  


### 2. Compiling a RAML file.

  * If using a tool like Atom, then the RAML file is auto-compiled.  
  * For External Tools, you can clone the repo and validate the RAML by providing the path
     + [RAML-Local-Mock-Service : Let's you deploy the RAML as well](https://github.com/bandikishores/mock-service-raml-vertx) (Recommended : Description of Usage is provided below)
     + [RAML-Cop](https://github.com/thebinarypenguin/raml-cop)
     + [Another-Validator](https://github.com/isaacloud/raml-validator)
  


### 3. Compiling & Deploying a RAML file.

  * You can make use of [RAML Mock Service](https://github.com/bandikishores/mock-service-raml-vertx) to deploy the RAML changes in your local box.
     + Either by Downloading this [jar](https://drive.google.com/file/d/0B0l-Cm-uMwrBQnFjMTQ3dElKaGM/view?usp=sharing) **OR**
     + Clone the provided Repo into your local machine.
     + Run  
> mvn clean install 

       from the path where pom.xml is present in the cloned repo.
     + Once successfully Built, Run  
> java -jar vertx/target/mock-service.jar [Path-To-RAML-Folder] 

       This would Compile & Deploy the RAML services in your local box.
     + If the server is up and running with no errors, then hit the below URL to check if the service was deployed successfully  

> http://localhost:4123/[Resource-Path-Including-Base-Path]  

> Ex: http://localhost:4123/bankService/v2/userList.json 

  * If the response from the example section provided appears then the service is working fine. 
    + Alternatively, you can use Postman to check the response based on get/post method types.
  


### 4. Adding External Servers.

  * If a resource requested by user "/getAdminList.json" was not present in RAML but the request can be fulfilled by another existing actual service, Then Add External Service function can be used to achieve it.
     + If an external service is configured to listen to a specific baseURI and if the resource is not found in RAML, then the Mock Service can forward this request to an already existing actual server/service.
     + The actual server on responding to this request will send the data back to Mock Service. Which would then send this data back to the client.
     + To use it, you need to access the **ADMIN Port - 4124**
> http://localhost:4124/


     + Say the resource "/getAdminList.json" was not defined in the RAML contract. In which case you would like to get this info from third party/External server. <br/>
       Then go to Admin URL mentioned above and add the below details
       > For URL http://mybankdomain.com:8080/bankService/getAdminList.json <br/>
         1. BaseURI - bankService <br/>
         2. Port - 8080 <br/>
         3. Hostname - mybankdomain.com <br/>

     + After Adding the Server with required info, make the request again and you'll be able to get the contents from that server as well.
<br/><br/>
  


### 5. Generating Documentation from RAML file.

  * Make use of the [RAML2HTML](https://github.com/raml2html/raml2html) Generator, to create documentation for the RAML files.
     + Install it using
> npm i -g raml2html

     + Usage.
> raml2html [path-to-raml-file] > [documentation-to-save.html]  

> Ex: raml2html bank_controller.raml > bank_controller.html  
   

### 6. Local Parser & Temporary Local Test - Doesn't provide Mock Service.

* [APIConsole](https://github.com/mulesoft/api-console) provides a UI based mechanism to validate & test the RAML files.
* However it doesn't support Uploading of multiple RAML files and there's no support for Mock Services.
* This provides a feature to validate the RAML file using an UI in your local without online tools.
* Supports Docker image deployment. So npm and other dependencies will be wrapped in the Docker Image.
* How to use
     + Once after cloning the repo, go to the folder where DockerFile is present.
> docker build -t api_console .
> docker run -p 9000:9000 -d --name=api_console api_console
     + Access the service at
> http://localhost:9000/ 
   

### 7. Things to Consider while developing New services

* Always update the version number based on the changes made.
* Always go over existing services to make a list of components that can be re-used. Components like
     + Traits
     + Resource Types
     + Schema
     + Resources
* When defining a Trait (AKA Query Parameter):
     + Provide an example of how the attribute may look like.
     + Always mention if the field is required or not.
     + Check if a Default Value can be provided.
     + If Type String
       - Always provide a Pattern which suggests what are the valid values.  <br/>
         Ex: For userId -> pattern: "[a-zA-Z0-9]+{1}"
       - Provide Minimum length for the String (If Applicable)
     + If Type Integer
       - Provide what's the minimum value (If Applicable)
     + If Type Enum (If Boolean, use Enum Instead and specify true or false as values)
       - Provide the list of all Eligible Enums.
* When defining a Schema:
     + The parser currently cannot support References support by Schema Draft3 on-wards. This is indirectly achievable by hosting the schema in a URL and providing the complete path in its reference.
     + Create different files (If not Present) for each object that is being used in the response.
* When defining a ResourceTypes (AKA, A Resource or Portion of Resource):
     + Check if a certain resourceType can be re-used. If yes, then define them in a file and include it.
     + If a major content of a resourceType can be re-used. Then for the un-used section define "placeholder". <br/>
While using the resourceType in a resource, re-define the contents of that portion. 
* Always ensure the RAML is completely deploy-able using the Mock Service and Document generator is able generate the documentation for it.
* Refer to [Complex Examples](https://github.com/mulesoft/api-console/tree/master/dist/examples) for references to how RAML files can be written.
