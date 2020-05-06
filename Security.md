
---

## Table of contents

1. [Broken Access Control](#Broken-Access-Control) 
2. [Sensitive Data Exposure](#Sensitive-Data-Exposure)
3. [DNS Prefetch Control](#DNS-Prefetch-Control)
4. [Content Security Policy](#Content-Security-Policy)
5. [Referrer Policy](#Referrer-Policy)
6. [Hide Powered By](#Hide-Powered-By)
7. [Cross Site Scripting](#Cross-Site-Scripting)
8. [Strict Transport Security](#Strict-Transport-Security) 
9. [X Frame Options](#X-Frame-Options)
10. [Insufficient Logging And Monitoring](#SInsufficient-Logging-And-Monitoring)

---


## Broken Access Control

Broken Access Control ranks 5th in the 2017 OWASP Top 10 web application vulnerabilities. But what is Broken Access Control?

Let’s first understand the difference between Broken Authentication and Broken Access Control. There is a key difference to properly distinguish between them. The best way to explain that would be a simple example.

### What is Broken Access Control?

Suppose you visit our [website](https://devwebapp.herokuapp.com). Quickly, you find an exposed administration dashboard page without authentication. In this case, it is clearly an authentication issue. But then you proceed with  authentication and you log in as a normal user and find that you still have access to the dashboard page. In this case, we forgot to validate if the user is authorized to access the admin dashboard.

Therefore, this vulnerability happens when the application fails to properly validate authorization after the user has been authenticated.

### Broken Access Control vulnerabilities Remediation

There are many vulnerabilities under the Access Control category. This section covers some of them.

- **IDOR: Insecure Direct Object Reference**

This vulnerability happens when the application doesn’t properly validate access to resources through IDs.
There can be many variables in the application such as “id”, “pid”, “uid”. Although these values are often seen as HTTP parameters, they can be found in headers and cookies/tokens. The attacker can access, edit or delete any of other users’ objects by changing the values. This vulnerability is called **IDOR**.

<h3 align="center">
    <a><img width="480" height="330" src="https://lh5.googleusercontent.com/VmLyyGH7dGxUOl60h97Lr57F7dcnDD8DmUMCZTD28BKivVI51BLPIqL0RmcxMPsmgXgvAqY8WcQ-Jyv5FhRiCBueX9Wj0HSCBhE-_SvrDdA6_wvDmtMSizlRsHNvTJHuy36LG47lstLpTqLK" alt="IDOR attack" /></a>
</h3>

   * **IDOR vulnerability with direct reference to database objects attack scenarios**

**Scenario #1**: For example, a user on our website wants to updating their username using the /users/123 endpoint. However, the user whose id is 123 can also access other orders by simply changing the order id. This is the simplest scenario, but there are many other techniques to exploit an IDOR vulnerability.

**Scenario #2**: Imagine an our application exposing a service accepting users's ID in order to return the user information and for which the format/pattern of the user ID is the following:

`user-000, user-001, user-002`

Based on this, an attacker can build a collection of valid ID  and write a script to get users from `user-000` to `user-099`.

  * **IDOR vulnerability with direct reference to static files attack scenario**

DOR vulnerabilities often arise when sensitive resources are located in static files on the server-side filesystem. 

**Scenario #1**: For example, a website might save chat message transcripts to disk using an incrementing filename, and allow users to retrieve these by visiting a URL like the following:

`https://devwebapp.herokuapp.com/static/123.txt`

In this situation, an attacker can simply modify the filename to retrieve a transcript created by another user and potentially obtain user credentials and other sensitive data.

### Broken Access Control Remediation

There are several access control models, such as : 

- Role based Access Control (RBAC)
- Mandatory Access Control
- Permission Based Access Control
- Discretionary Access Control

When developing the application, we chose to work the **Role based Access Control** based on our application's requirements.

Remediating of access control vulnerabilities involved changes to the functionality of application code. These changes were about implementing server-side checks to ensure that the users attempting to access or modify data have rights to access or modify the data, and changing default behavior to deny access/modification unless access is explicitly granted. 

To implement role-based access control in our application, we needed to have users whom are granted access to certain resources based on their roles. To tackle the implementation of an **RBAC** we used a package from npm called **`accesscontrol`**

Each user have a specific role and that’s very important. To meet the application's requirements, we have just three roles as specified in the enum property, permissions for each role. Mongoose provides a handy default property that enables us specify what the default value for a field should be if one isn’t specified when a user is created.

Users's roles are defined in this file [here](https://github.com/danny00747/mean-stack-web-app/blob/master/server-side/models/users.js "user model"). We defined what fields should be allowed to get stored in the database for each user and also what type of value each field should have. 

- **Creating roles with AccessControl** 

In [this](https://github.com/danny00747/mean-stack-web-app/blob/master/server-side/controllers/roles.js "user roles") file, we created specific roles and define permissions on each role for accessing resources. All roles and permissions were created using the **Accesscontrol** package, it provides some handy methods for creating roles and defining what actions can be performed by each role, the grant method is used to create a role while methods such as **readAny**, **updateAny**, **deleteAny**, etc… are called action attributes because they define what actions each role can perform on a resource.

- **Testing the RBAC implementation**

We used Postman to test our application, it provides handy tools that we can use to send requests to an API. First of all, let’s create a user with a basic role:

<h1 align="center">
    <a><img width="700" height="420" src="https://github.com/danny00747/mean-stack-web-app/blob/master/wiki/images/rbac2.png" alt="rbac" /></a>
</h1>

In the image above, we use Postman to send a request to our Node API to create a new user with a basic role, the response contains the created user details along with an access token, which will be sent along in the header when making a request to any secure route, so make sure you store that token somewhere.

Let’s try and access one of the secure routes, specifically the route that allows a user to retrieve all existing users. It is expected that the user wouldn’t be granted access to that route because they have a role with insufficient permissions. Once again we used Postman to test this:

<h1 align="center">
    <a><img width="700" height="420" src="https://github.com/danny00747/mean-stack-web-app/blob/master/wiki/images/rbac1.PNG" alt="rbac" /></a>
</h1>

As you can see above, a message is sent when the user tries to access that route because they don’t have enough permission attributed to their role to perform the required action there. Lastly, create a new user with an admin role and then try accessing any of the restricted routes.

<h1 align="center">
    <a><img width="700" height="420" src="https://github.com/danny00747/mean-stack-web-app/blob/master/wiki/images/rbac3.png" alt="rbac" /></a>
</h1>

And then let’s try accessing the route to get the information of all users that have signed up:

<h1 align="center">
    <a><img width="700" height="420" src="https://github.com/danny00747/mean-stack-web-app/blob/master/wiki/images/rbac4.png" alt="rbac" /></a>
</h1>

As we can see, the user will a role of an admin was allowed to access the route and was able to get the details of all existing users. These restrictions are used on front end side of the application, a user can't have access to a page which contents are beyond their permissions. 

## Sensitive Data Exposure

As the name suggests, this security threat occurs when the web application doesn’t adequately protect sensitive information like session tokens, passwords, banking information, location, health data, or any other similar crucial data whose leak can be critical for the user.

### Sensitive Data Exposure Vulnerability 

- Hardcoding data like tokens, secret keys, passwords in the source code.

- Logging sensitive data in server logs.

- Data stored in plain text, such as passwords or credit card data

- Lack of HTTPS on authenticated pages

- Using old or weak cryptographic algorithms.

- Hashed passwords with lack of salt, making the password easily cracked

Passwords can be exposed when hashed passwords are stored without salt, meaning it was not fully protected via cryptography, making the password easily unencrypted. Hashed and salted passwords refer to the storage of the password on the server, in which the password (salted or not) is converted into a type of word puzzle that the server knows how to read. If a website’s hashing isn’t strong, then passwords can easily be read during a data exposure.

### Sensitive Data Exposure Vulnerability Attack Scenarios

- **Use of unsalted or simple hashes to store sensitive data**

**Scenario #1**: The password database uses unsalted or simple hashes to store everyone’s passwords. A file upload flaw allows an attacker to retrieve the password database. All the unsalted hashes can be exposed with a rainbow table of pre-calculated hashes. Hashes generated by simple or fast hash functions may be cracked by GPUs, even if they were salted.








## DNS Prefetch Control

## Content Security Policy

## Referrer Policy

## Hide Powered By

## Cross Site Scripting

## Strict Transport Security

## X Frame Options

## Insufficient Logging And Monitoring
