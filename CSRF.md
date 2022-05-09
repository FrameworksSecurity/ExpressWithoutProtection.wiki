_In this section, you will learn how to make an unauthorized POST petition from any external web pages, programs, or mobile apps to this application (MVCBlogExpress)._

## Execution

1. Make sure Wampserver or Xampp is running.

2. Copy this link on your browser: _http://127.0.0.1:8000_ (Refresh if you're already on this page).

3. Click on the **posts section** or "**POSTS**" tab.

<a href="https://ibb.co/k1RWmDc"><img src="https://i.ibb.co/FVSjHY7/express1.png" alt="express1" border="0"></a>

4. Write whatever you want (Both post title and post description fields are both required) and click on "Submit".

<a href="https://ibb.co/wSY1h0F"><img src="https://i.ibb.co/dP7y4Ww/ccc11.jpg" alt="ccc11" border="0"></a>

**_You just check that the application works normally._**

## Postman

_In the previous section, you added a post successfully but it's necessary to check that the last form will be the **only** option to add a post by forbidding to add information from other sources like web pages or mobile apps to do it. So you're going to add a post from an external app, in this case, you can use the **Postman** program._

1. Download and Install it: **https://www.postman.com/downloads/**.

2. Change HTTP Method (By Clicking) from "**GET**" to "**POST**".

<a href="https://ibb.co/QMPRh23"><img src="https://i.ibb.co/L1xWBLX/csrf1.png" alt="csrf1" border="0"></a>

3. Copy the following URL on the _"Request URL" field._ 

`http://127.0.0.1:8000/posts/save`

<a href="https://ibb.co/cbQvnJW"><img src="https://i.ibb.co/dbDcYBN/csrf2.png" alt="csrf2" border="0"></a>

4. Click on the "Body" tab, next click on "raw" and change **"Text"** to **"JSON"**.

<a href="https://ibb.co/4PzXjmV"><img src="https://i.ibb.co/zGpBSn4/express4.png" alt="express4" border="0"></a>

5. Add the following code to the blank space.

`{
    "title":"Article",
    "description":"The best article of the world"
}`

<a href="https://ibb.co/v4Pdyh4"><img src="https://i.ibb.co/CK79C6K/express5.png" alt="express5" border="0"></a>

<a href="https://ibb.co/x7QStVV"><img src="https://i.ibb.co/crdcSzz/express6.png" alt="express6" border="0"></a>

6. Click on the "Send" button

<a href="https://ibb.co/MkgDy4S"><img src="https://i.ibb.co/VYLW0Z9/express7.png" alt="express7" border="0"></a>

7. You'll see a status code "200:OK", Which means the HTTP request was accepted

<a href="https://ibb.co/JtG164D"><img src="https://i.ibb.co/yPZ9v1H/express8.png" alt="express8" border="0"></a>

## Checking HTTP request

1. After Sending the request, go back to http://127.0.0.1:8000/posts. 

<a href="https://ibb.co/KW8CR2H"><img src="https://i.ibb.co/2dpXmvB/pruebahacked.jpg" alt="pruebahacked" border="0"></a>

_As you can see, the data was saved, which indicates you were able to send information through an external app besides the application's form, which means there's a CSRF vulnerability because you were not supposed to do it._

2. Go to http://127.0.0.1/phpmyadmin/ (If the session was closed by inactivity, just log in again by writing in username **_root_** and clicking on "Go").

_2a. Expand "**blog.**"_

_2b. Expand "**blog_express.**"_

_2c. Click on "**posts.**"_

<a href="https://imgbb.com/"><img src="https://i.ibb.co/F8VbXG9/express2.png" alt="express2" border="0"></a>

<a href="https://ibb.co/fGWF18F"><img src="https://i.ibb.co/x8bLCmL/pruebahacked2.jpg" alt="pruebahacked2" border="0"></a>

**_Now you can see the data added from the external app, which indicates there's a CSRF vulnerability._**

## CSRF Vulnerability 

ExpressJS doesn't use to come with automatical protection against CSRF attacks, so you need to install specialized libraries, for example, **"csurf"**, if you want to see the protection, go to **[CSRF Protection ExpressJS](https://github.com/FrameworksSecurity/ExpressWithProtection/wiki/CSRF)**