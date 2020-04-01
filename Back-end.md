# Table of contents 

<table>
  <thead>
    <tr>
      <th><a href="#installation">Install</a></th>
      <th><a href="#Packages-Overview">Packages</a></th>
      <th><a href="#File-Structure">Files</a></th>
      <th><a href="#REST-API">REST API</a></th>
      <th><a href="#Features">Features</a></th>
      <th><a href="#Authentication">Authentication</a></th>
      <th><a href="#RBAC">RBAC</a></th>
      <th><a href="#Api-Doc">Api Doc</a></th> 
      <th><a href="#License">License</a></th> 
   </tr>
  </thead>
</table>

## Installation

with [**npm**](https://www.npmjs.com/package/accesscontrol): `npm i accesscontrol --save`  
with [**yarn**](https://yarn.pm/accesscontrol): `yarn add accesscontrol`

For the backend side of this MEAN web application, before anything else, you need to make sure you have node or yarn, nodemon installed and others packages that i will get to in a min. All  can  be  installed  on  Windows, macOS, and all mainstream Linux distributions.

## Packages Overview

In every Node application, you should have a file in the root folder of the application called `package.json`. This file can contain various metadata about a project, including the packages that it depends on to run. The following listing shows the `package.json` file that you can find in the root folder of the backend side of this application.

```json
{
  "name": "server",
  "version": "1.0.0",
  "type": "module",
  "description": "back end server with node.js",
  "main": "app.js",
  "scripts": {
    "start": "node ./bin/www",
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "repository": {
    "type": "git",
    "url": "https://github.com/danny00747/mean-stack-web-app.git"
  },
  "keywords": [
    "backend",
    "server"
  ],
  "author": "Daniel Olivier",
  "license": "MIT",
  "dependencies": {
    "accesscontrol": "^2.2.1",
    "bcryptjs": "^2.4.3",
    "body-parser": "^1.19.0",
    "consola": "^2.11.3",
    "cors": "^2.8.5",
    "dotenv": "^8.2.0",
    "express": "^4.17.1",
    "jsonwebtoken": "^8.5.1",
    "mongoose": "^5.9.3",
    "mongoose-unique-validator": "^2.0.3",
    "passport": "^0.4.1",
    "passport-jwt": "^4.0.0",
    "readline": "^1.3.0",
    "watch": "^1.0.2"
  },
  "devDependencies": {
    "@types/express": "^4.17.1",
    "@types/mongoose": "^5.7.3"
  }
}

```

Any  Node  application  or  module  can  have  dependencies  defined  in  a  `package.json` file. Installing them is easy and is done the same way regardless of the application or module. Using a terminal prompt in the same folder as the `package.json` file, run the following command : 

>``` npm install ```

This command tells npm to install all the dependencies listed in the package.json file. When you run it, npm downloads all the packages listed as dependencies and installs them  in  a  specific  folder  in  the  application,  called  node_modules. npm installs each package into its own subfolder because each one is effectively a Node package in its own right. 

As such, each package also has its own package.json file defining the metadata, including the specific dependencies. It’s quite common for a package to have its own node_modules folder. You don’t need to worry about manu-ally installing all the nested dependencies, though, because this task is handled by the original `npm install` command

### Dependencies

- accesscontrol
  
It's a Role and Attribute based Access Control for Node.js. 

Many RBAC (Role-Based Access Control) implementations differ, but the basics is widely adopted since it simulates real life role (job) assignments. But while data is getting more and more complex; you need to define policies on resources, subjects or even environments. This is called ABAC (Attribute-Based Access Control).

With the idea of merging the best features of the two (see this NIST paper); this library implements RBAC basics and also focuses on resource and action attributes.

This library was used to set up permissions and roles for different users such as admin, teacher and students. 

- bcryptjs 

NPM bcryptjs is a library to hash and compare the passwords in Node.

To create a secure application, it is always considered a safe practice NOT to store a user’s password in the database in plain text format. If not in plain text format, then what else we can do?

Here is the solution, generate a hash (complex string and numbers) and store that hash in the database. You can decipher your hashed password later by using the comparing method.

- body-parser

It's a Node.js body parsing middleware.

body-parser does what it says it does: it parses the HTTP request body. This is usually necessary when you need to know more than just the URL being hit, more specifically in the context of a POST, PATCH or PUT HTTP request where the information you want is contained in the body.

Using body parser allows you to access req.body from within your routes, and use that data for example to create a user in a database.

A lot of frameworks other than Express have this functionality baked into the library, Express being the minimalistic framework it is, has this as a separate middleware module.

- passport-jwt

A Passport strategy for authenticating with a JSON Web Token.

This module lets you authenticate endpoints using a JSON web token. It is intended to be used to secure RESTful endpoints without sessions.

- Others Dependencies

They are self-explanatory

### File Structure

The backend is built in the MVC architecture. MVC architecture separates the data (model), the display (view) and the application logic (controller). This separation aims to remove any  tight  coupling  between  the  components,  theoretically  making  code  more  maintainable and reusable. But this the backend is a REST API express app there are no views. Instead of views, there are routes that define the API endpoints. 

### REST API

A REST API is a stateless interface to your application. In the case of the MEAN stack,the REST API is used to create a stateless interface to your database, enabling a way for other applications to work with the data. REST APIs have an associated set of standards. 

Although you don’t have to stick to these standards for your own API, it’s generally best to, as it means that any API you create will follow the same approach. It also means that you’re used to doing things the “right” way if you decide that you’re going to make your API public. In basic terms, a REST API takes an incoming HTTP request, does some processing, and always sends back an HTTP response

<table>
    <thead>
        <tr>
            <th>Action</th>
            <th>URL path</th>
            <th>Example</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Create new question</td>
            <td>/question</td>
            <td>http://webapp.com/api/question</td>   
         </tr>
         <tr>
             <td>Read list of questions</td>
             <td>/questions</td>
             <td>http://webapp.com/api/questions</td>   
        </tr>
        <tr>
             <td>Read a specific question</td>
             <td>/question/:questionId</td>
             <td>http://webapp.com/api/question/123</td>  
         </tr>
         <tr>
             <td>Update a specific question</td>
             <td>/question/:questionId</td>
             <td>http://webapp.com/api/question/123</td>  
         </tr>
         <tr>
             <td>Delete a specific question</td>
             <td>/question/:questionId</td>
             <td>http://webapp.com/api/question/123</td>  
         </tr>
    </tbody>
</table> 

The API documentation available [here](https://danny00747.github.io/mean-stack-web-app/ "api doc")

## Features

### Backend Nodejs features 

- [x] Server runs on port 5000
- [x] All CRUD ops possible on questions model
- [x] All CRUD ops possible on reviews model
- [x] All CRUD ops possible on users model
- [x] Can register user who is directly stored in a the database
- [x] Stores hashed passwords in the database
- [x] Can authenticate user with valide a valid JWT 
- [x] Can assign users roles such as admin, teacher and student
- [x] All users of the application have permissions as to what they are allowed to do or not to do. 
- [x] An error handler is available at every level of the application to avoid crashing the server.   

## Authentication

In this section before you read any further you need to be familiar with these libraries: `passport-jwt` `jsonwebtoken` `passport` cause it won't be explained in the details here.

Since we are using JWTs, we need to authenticate every single request that goes to a protected route, and thus, 
we used the **`passport.authenticate()`** method a lot more.









<table>
    <thead>
        <tr>
            <th>Action</th>
            <th>Possession</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan="2">
            <b>C</b>reate<br />
            <b>R</b>ead<br />
            <b>U</b>pdate<br />
            <b>D</b>elete<br />
            </td>
            <td>Own</td>
            <td>The C|R|U|D action is (or not) to be performed on own resource(s) of the current subject.</td>
        </tr>
        <tr>
            <td>Any</td>
            <td>The C|R|U|D action is (or not) to be performed on any resource(s); including own.</td>
        </tr>   
    </tbody>
</table>  

## RBAC

You can call `.can(<role>).<action>(<resource>)` on an `AccessControl` instance to check for granted permissions for a specific resource and action.


## Defining All Grants at Once

You can pass the grants directly to the `AccessControl` constructor.
It accepts either an `Object`

## Api Doc

You can read the full [**API reference**][docs] with lots of details, features and examples.  
And more at the [F.A.Q. section][faq].

## License

[**MIT**][license].

[docs]:http://onury.io/accesscontrol/?api=ac
[faq]:http://onury.io/accesscontrol/?content=faq
[rbac]:https://en.wikipedia.org/wiki/Role-based_access_control
[abac]:https://en.wikipedia.org/wiki/Attribute-Based_Access_Control
[crud]:https://en.wikipedia.org/wiki/Create,_read,_update_and_delete
[nist-paper]:http://csrc.nist.gov/groups/SNS/rbac/documents/kuhn-coyne-weil-10.pdf
[changelog]:https://github.com/onury/accesscontrol/blob/master/CHANGELOG.md
[license]:https://github.com/onury/accesscontrol/blob/master/LICENSE