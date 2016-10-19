                                                     Lab8

**Application** : Java Web application to convert Kmph to mph and vice versa.

**Tools Used:**

1. Eclipse jee Neon
2. Apache Tomcat 0.9


**Working:**

Launch the appication will generate the below HTML page, which will help us for passing the parameter and use the two service.

![](https://github.com/sujitha93/Advanced-Software-Engineering/blob/master/lab8/Documentation/index_page.PNG)

 1. Conversion of kmph to mph without any parameters as 36.0

 ![](https://github.com/sujitha93/Advanced-Software-Engineering/blob/master/lab8/Documentation/ktoM%20Default.PNG)

 2. Conversion of kmph yo mph with parameter as 0

 ![](https://github.com/sujitha93/Advanced-Software-Engineering/blob/master/lab8/Documentation/kTom%20with%200.PNG)

 3. Conversion of kmph to mph with parameter as 70.9

 ![](https://github.com/sujitha93/Advanced-Software-Engineering/blob/master/lab8/Documentation/ktoM%20with%2070.9.PNG)

 4. Conversion of mph to kmph without any parameter 10.0

![](https://github.com/sujitha93/Advanced-Software-Engineering/blob/master/lab8/Documentation/mToK%20Default.PNG)

 5.Conversion of mph to kmph with parameter as 0

 ![](https://github.com/sujitha93/Advanced-Software-Engineering/blob/master/lab8/Documentation/mToK%20with%200.PNG)

 6.Conversion of mph to kmph with parameter as 160

![](https://github.com/sujitha93/Advanced-Software-Engineering/blob/master/lab8/Documentation/mTo%20K%20with%20160.PNG)


# Test Cases:

For the generated 6 outputs, 6 test cases are executed.

1. The functionality of the services are defined in ktomConvert and mtokConvert functions.

![](https://github.com/sujitha93/Advanced-Software-Engineering/blob/master/lab8/Documentation/functionDeclerationForTest.PNG)

2. Below are the three test cases written for ktomConvert

![](https://github.com/sujitha93/Advanced-Software-Engineering/blob/master/lab8/Documentation/kToMTestCases.PNG)

3. Below are the three test cases written for mtokConvert

![](https://github.com/sujitha93/Advanced-Software-Engineering/blob/master/lab8/Documentation/mToKTestCases.PNG)

4. The test3() fails as the output is given as 19.69444444444444 instead of 19.694444444444443

![](https://github.com/sujitha93/Advanced-Software-Engineering/blob/master/lab8/Documentation/test3_Failed.PNG)

5. Finally all the 6 test cases are pass.

![](https://github.com/sujitha93/Advanced-Software-Engineering/blob/master/lab8/Documentation/AllPassTestCases.PNG)


References:

1. Class tutorial
2. [https://www.checkyourmath.com/convert/speed/per_hour/mph_km_per_hour.php](https://www.checkyourmath.com/convert/speed/per_hour/mph_km_per_hour.php)
3. [http://www.w3schools.com/](http://www.w3schools.com/)






