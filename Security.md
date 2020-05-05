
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

Suppose you visit our [webiste](https://devwebapp.herokuapp.com). Quickly, you find an exposed administration dashboard page without authentication. In this case, it is clearly an authentication issue. But then you proceed with  authentication and you log in as a normal user and find that you still have access to the dashboard page. In this case, the we forgot to validate if the user is authorized to access the admin dashboard.

Therefore, this vulnerability happens when the application fails to properly validate authorization after the user has been authenticated.

### Broken Access Control vulnerabilities

Based on the definition above, there are many vulnerabilities under the Access Control category. This section covers some of them.

- **IDOR: Insecure Direct Object Reference**

This vulnerability happens when the application doesn’t properly validate access to resources through IDs. For example, an application a user wants to updating their username using the /users/123 endpoint. However, the user whose order id is 123 can also access other orders by simply changing the order id. This is the simplest scenario, but there are many other techniques to exploit an IDOR vulnerability.

## Sensitive Data Exposure

## DNS Prefetch Control

## Content Security Policy

## Referrer Policy

## Hide Powered By

## Cross Site Scripting

## Strict Transport Security

## X Frame Options

## Insufficient Logging And Monitoring
