# jersey-basic-auth
## Environment Setup

### Install maven

Download Mysql or install MySql. I am testing this with a standalone mysql. I am running this as user root and password is empty as below. 
1. `mysqld.exe --console --standalone`
2. `mysql -uroot`

### Create a database called **test**

Create a table named user with the following schema.

     +--------+--------------+------+-----+---------+----------------+
     | Field  | Type         | Null | Key | Default | Extra          |
     +--------+--------------+------+-----+---------+----------------+
     | id     | int(11)      | NO   | PRI | NULL    | auto_increment |
     | name   | varchar(100) | NO   |     |         |                |
     | salary | mediumtext   | NO   |     |         |                |
     +--------+--------------+------+-----+---------+----------------+

Clone the repository using `git clone https://github.com/edipesh19/jersy-basic-auth.git` command or directly download the zip
Import to ecplise

### Import to Ecplise
File -> Import -> Under Maven choose "Existing maven projects" -> Click browse and locate the path where the repository is cloned -> Click Finish Right click on project -> Maven -> Update Project -> Select simple-resrapi -> click OK Download tomcat 9 and add that server to ecplise. Follow the [link](https://www.youtube.com/watch?v=PH-bK3g2YmU) for details.

Right click on project select Run As -> Run on Server -> Select Tomcat 9 -> click Next -> If the app is not added add that using Add button -> Click Finish
Run the app

Go to the root path "simple-restapi" where pom file is present. run the following command which will create a war file inside the target folder. `mvm package` deploys the war file in a container like a tomcat I have tested this app with tomcat 9.

# Test using postman 
Run postman import the collection "[Collection](https://github.com/edipesh19/jersy-basic-auth/blob/master/Basic_Auth.postman_collection.json)" present in the project root folder and Run the APIs Otherwise follow the manual steps as below Do a get call with http://localhost:8080/simple-restapi/restapi/myresource URL no need of Authorization header because it is not secured. Do a get call to http://localhost:8080/simple-restapi/restapi/secured/user with Authorization header as Basic Auth and username is admin password is password

# Test using Curl
Below is secured hence no need to pass any header 
* `curl -X GET -i http://localhost:8080/simple-restapi/restapi/myresource` 
You will get the response as **Got it!**

Below resource is secured with Basic Authentication hence you have to pass the Authorization header as shown below.

* `curl -X GET -i http://localhost:8080/simple-restapi/restapi/secured/user `
* `curl -X GET -H 'Authorization: Basic YWRtaW46cGFzc3dvcmQ=' -i http://localhost:8080/simple-restapi/restapi/secured/user`


# Branch details
`master `branch is current developement branch. `auth/basic` branch support sample implementation of Basic Authentication.
