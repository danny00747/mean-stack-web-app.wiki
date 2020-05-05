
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

   * IDOR vulnerability with direct reference to database objects attack scenarios****

**Scenario #1**: For example, a user on our website wants to updating their username using the /users/123 endpoint. However, the user whose id is 123 can also access other orders by simply changing the order id. This is the simplest scenario, but there are many other techniques to exploit an IDOR vulnerability.

**Scenario #2**: Imagine an our application exposing a service accepting users's ID in order to return the user information and for which the format/pattern of the user ID is the following:

`user-00000, user-00001, user-00002`

Based on this, an attacker can build a collection of valid ID  and write a script to get users from user-00000 to user-99.

  * IDOR vulnerability with direct reference to static files attack scenario

DOR vulnerabilities often arise when sensitive resources are located in static files on the server-side filesystem. 

**Scenario #1**: For example, a website might save chat message transcripts to disk using an incrementing filename, and allow users to retrieve these by visiting a URL like the following:

`https://devwebapp.herokuapp.com/static/123.txt`

In this situation, an attacker can simply modify the filename to retrieve a transcript created by another user and potentially obtain user credentials and other sensitive data.

### Broken Access Control remediation

There are several access control models, such as : 

- Role based Access Control (RBAC)
- Mandatory Access Control
- Permission Based Access Control
- Discretionary Access Control

When developing application, we chose to work the **Role based Access Control** based on the application's requirements.

Remediating of access control vulnerabilities involved changes to the functionality of application code. These changes were about implementing server-side checks to ensure that the users attempting to access or modify data have rights to access or modify the data, and changing default behavior to deny access/modification unless access is explicitly granted. 

To implement role-based access control in our application, we needed to have users in our application whom are granted access to certain resources based on their roles. To tackle the implementation of an **RBAC** we used a package from npm called **`accesscontrol`**

## Sensitive Data Exposure

## DNS Prefetch Control

## Content Security Policy

## Referrer Policy

## Hide Powered By

## Cross Site Scripting

## Strict Transport Security

## X Frame Options

## Insufficient Logging And Monitoring
