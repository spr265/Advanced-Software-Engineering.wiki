
                                                    # Lab10

# Application: Simple REST web application where the data during registration is saved into MongoDB and CRUD operations are performed. 

# Technology Used:

1. HTML
2. Java Script
3. node.js

# Tools:
1. JetBrains WebStorm 2016.2.2
2. MongoDB
3. Amazon web services

# Wireframes:

Registration Page

![](https://github.com/sujitha93/Advanced-Software-Engineering/blob/master/lab10/documentation/register_wireframe.PNG)

Sign In Page:

![](https://github.com/sujitha93/Advanced-Software-Engineering/blob/master/lab10/documentation/signIn_wireframe.PNG)

Home Page:

![](https://github.com/sujitha93/Advanced-Software-Engineering/blob/master/lab10/documentation/home_wireframe.PNG)

# Working:

Step 1: Login into mlab.com.

![](https://github.com/sujitha93/Advanced-Software-Engineering/blob/master/lab10/documentation/NoCollection.PNG)

Step 2: Creating a collection "User_Database"

![](https://github.com/sujitha93/Advanced-Software-Engineering/blob/master/lab10/documentation/User_Database_Collections.PNG)

Step 3: Running the server and server runs on http://127.0.0.1:3000/. Accessing the signup page throw server.

![](https://github.com/sujitha93/Advanced-Software-Engineering/blob/master/lab10/documentation/User_Registration.PNG)

Step 4: **Create** :When user enters data and clicks on register the data gets saved into mongo db.

![](https://github.com/sujitha93/Advanced-Software-Engineering/blob/master/lab10/documentation/Create_User_mlab.PNG)

Step 5: User sign in and clicks on signin and its navigated to home page where all the users are displayed.

![](https://github.com/sujitha93/Advanced-Software-Engineering/blob/master/lab10/documentation/signup.PNG)

Step 6: **Read:** Upon Login all the users in the tables are displayed.

![](https://github.com/sujitha93/Advanced-Software-Engineering/blob/master/lab10/documentation/Create_User.PNG)

Step 7: Registering two more user into database.

![](https://github.com/sujitha93/Advanced-Software-Engineering/blob/master/lab10/documentation/3Users_mlab.PNG)

![](https://github.com/sujitha93/Advanced-Software-Engineering/blob/master/lab10/documentation/3users.PNG)


Step 8: Update : Updating the User Name in row 2 and its been reflecting in database.

![](https://github.com/sujitha93/Advanced-Software-Engineering/blob/master/lab10/documentation/updateTomegha_b.PNG)

![](https://github.com/sujitha93/Advanced-Software-Engineering/blob/master/lab10/documentation/update_mlab.PNG)


Step 9: **Delete** : When user clicks on "DELETE" that particular row is deleted and is reflected in database.

![](https://github.com/sujitha93/Advanced-Software-Engineering/blob/master/lab10/documentation/delete_reshmi.PNG)

![](https://github.com/sujitha93/Advanced-Software-Engineering/blob/master/lab10/documentation/delete_malb.PNG)

# Performance Testing:

![](https://github.com/sujitha93/Advanced-Software-Engineering/blob/master/lab10/documentation/performance_testing1.PNG)

![](https://github.com/sujitha93/Advanced-Software-Engineering/blob/master/lab10/documentation/performance_testing1.PNG)

## Deploying application into Amazon Web Service:

Step 1: Create an account and login into aws. Create a application.

![](https://github.com/sujitha93/Advanced-Software-Engineering/blob/master/lab10/documentation/aws_login_aselab10.PNG)

Step 2: Click on upload and deploy to upload the archive code.

![](https://github.com/sujitha93/Advanced-Software-Engineering/blob/master/lab10/documentation/aws_upload.PNG)

Step 3: Upload and generate the URL.

![](https://github.com/sujitha93/Advanced-Software-Engineering/blob/master/lab10/documentation/aws_generatedURL.PNG)

#  AWS URL

[aselab10.jpj4fti2we.us-west-2.elasticbeanstalk.com ](aselab10.jpj4fti2we.us-west-2.elasticbeanstalk.com )


## References:

1. Class Tutorial
2. [https://aws.amazon.com/](https://aws.amazon.com/)
3. [https://mlab.com/](https://mlab.com/)