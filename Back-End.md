
# A RESTful API in NodeJS build with the Express framework

Node.js is a JavaScript runtime environment that runs server-side. Within that environment, we can use JavaScript to build our software, our REST APIs, and invoke external services through their APIs. This fact is especially convenient for developers who are crossing over from front-end development as they should already be familiar with JavaScript, making the transition more natural. It also has the bonus of unifying all of the codebase under a single programming language.

REST stands for REpresentational State Transfer. REST is web standards based architecture and uses HTTP Protocol. It revolves around resource where every component is a resource and a resource is accessed by a common interface using HTTP standard methods.

A REST Server simply provides access to resources and REST client accesses and modifies the resources using HTTP protocol. Here each resource is identified by URIs/ global IDs. REST uses various representation to represent a resource like text, JSON, XML but JSON is the most popular one and the one we used in this application.

## Table of contents 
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
      <th><a href="#API-documentation">API doc</a></th> 
      <th><a href="#Postman">Postman</a></th> 
   </tr>
  </thead>
</table>

## Installation

For the backend side of this MEAN web application, before anything else, you need to make sure you have node or yarn, nodemon installed and others packages that i will get to in a min. All  can  be  installed  on  Windows, macOS, and all mainstream Linux distributions.

If it's not already the case, here is how to do it : 

* install [**node**](https://nodejs.org/en/download/)
* install [**yarn**](https://classic.yarnpkg.com/en/docs/install/#windows-stable)
* install [**nodemon**](https://www.npmjs.com/package/nodemon) : `npm install nodemon`

## Packages Overview

In every Node application, you should have a file in the root folder of the application called `package.json`. This file can contain various metadata about a project, including the packages that it depends on to run. The following listing shows the `package.json` file that you can find in the root folder of the backend side of this application.

```json
{
  "name": "server",
  "version": "1.0.0",
  "engines": {
    "node": "12.14.1"
  },
  "description": "back end server with node.js",
  "main": "app.js",
  "scripts": {
    "heroku-postbuild": "npm run install",
    "start": "node app.js",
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

>**``` npm install ```**

This command tells npm to install all the dependencies listed in the package.json file. When you run it, npm downloads all the packages listed as dependencies and installs them  in  a  specific  folder  in  the  application,  called  node_modules. npm installs each package into its own subfolder because each one is effectively a Node package in its own right. 

As such, each package also has its own package.json file defining the metadata, including the specific dependencies. It’s quite common for a package to have its own node_modules folder. You don’t need to worry about manu-ally installing all the nested dependencies, though, because this task is handled by the original `npm install` command.

It's possible that you encounter some errors after installing all dependencies due to the node version you have running on you machine. The backend side was built with the `node version 12.14.1`. So if you get node version errors, try to install the 12.14.1 version of node.

### Dependencies

- **accesscontrol**
  
It's a Role and Attribute based Access Control for Node.js. 

Many RBAC (Role-Based Access Control) implementations differ, but the basics is widely adopted since it simulates real life role (job) assignments. But while data is getting more and more complex; you need to define policies on resources, subjects or even environments. This is called ABAC (Attribute-Based Access Control).

With the idea of merging the best features of the two (see this NIST paper); this library implements RBAC basics and also focuses on resource and action attributes.

This library was used to set up permissions and roles for different users such as admin, teacher and students. 

- **bcryptjs**

NPM bcryptjs is a library to hash and compare the passwords in Node.

To create a secure application, it is always considered a safe practice NOT to store a user’s password in the database in plain text format. If not in plain text format, then what else we can do?

Here is the solution, generate a hash (complex string and numbers) and store that hash in the database. You can decipher your hashed password later by using the comparing method.

- **body-parser**

It's a Node.js body parsing middleware.

body-parser does what it says it does: it parses the HTTP request body. This is usually necessary when you need to know more than just the URL being hit, more specifically in the context of a POST, PATCH or PUT HTTP request where the information you want is contained in the body.

Using body parser allows you to access req.body from within your routes, and use that data for example to create a user in a database.

A lot of frameworks other than Express have this functionality baked into the library, Express being the minimalistic framework it is, has this as a separate middleware module.

- **passport-jwt**

A Passport strategy for authenticating with a JSON Web Token.

This module lets you authenticate endpoints using a JSON web token. It is intended to be used to secure RESTful endpoints without sessions.

- **Others Dependencies**

They are self-explanatory

### File Structure

The backend is built in the MVC architecture. MVC architecture separates the data (model), the display (view) and the application logic (controller). This separation aims to remove any  tight  coupling  between  the  components,  theoretically  making  code  more  maintainable and reusable. But this the backend is a REST API express app there are no views. Instead of views, there are routes that define the API endpoints. 

The backend's files structure can be found [here](https://github.com/danny00747/mean-stack-web-app/tree/master/server-side "files structure")

### REST API

A REST API is a stateless interface to your application. In the case of the MEAN stack,the REST API is used to create a stateless interface to your database, enabling a way for other applications to work with the data. REST APIs have an associated set of standards. 

Although you don’t have to stick to these standards for your own API, it’s generally best to, as it means that any API you create will follow the same approach. It also means that you’re used to doing things the “right” way if you decide that you’re going to make your API public. In basic terms, a REST API takes an incoming HTTP request, does some processing, and always sends back an HTTP response.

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

- [x] Express server runs on port 5000
- [x] All CRUD ops possible on questions model
- [x] All CRUD ops possible on reviews model
- [x] All CRUD ops possible on users model
- [x] Can register user who is directly stored in a the database
- [x] Stores hashed passwords in the database
- [x] Can authenticate users using Json Web Tokens 
- [x] Can assign users roles such as admin, teacher and student
- [x] All users of the application have permissions assigned to them defining what they are & aren't allowed to do.
- [x] An error handler is available at every level of the application to avoid crashing the server.   

## Authentication

In this section before you read any further you need to be familiar with these libraries: `passport-jwt` `jsonwebtoken` `passport` cause it won't be explained in the details here.

Since we are using JWTs, we need to authenticate every single request that goes to a protected route, and thus, 
we used the **`passport.authenticate()`** method a lot more.

The basic flow looks like this:

 1. User logs in with username and password
 2. Express server validates the username and password, signs a JWT, and sends that JWT back to the user.
 3. The user will store the JWT in the browser (this is where our Angular app comes in) via **localStorage**.
 4. For every request, Angular will add the JWT stored in localStorage to the Authorization HTTP Header
 5. For every request, the Express app will run the `passport.authenticate()` middleware, which will extract the JWT from 
    the Authorization header, verify it with a Public Key, and based on the result, either allow or disallow a user from 
    visiting a route or making an API call.

To authenticate using the `passport-jwt` strategy, the routes will look like so:

```js
router.get('/protected', passport.authenticate('jwt', { session: false }), (req, res, next) => {
    res.status(200).send('If you get this data, you have been authenticated via JWT!');
});
```
You can find the passport configuration [here](https://github.com/danny00747/mean-stack-web-app/blob/master/server-side/config/passport.js "passport config")

1. When a user visits a protected route, they will attach their JWT to the HTTP Authorization header
2. passport-jwt will grab that value and parse it using the **`ExtractJwt.fromAuthHeaderWithScheme("JWT")`** method.
3. passport-jwt will take the extracted JWT along with the options we set and call the `jsonwebtoken` library’s verify() 
   method.
4. If the verification is successful, `passport-jwt` will find the user in the database, attach it to the req object, and 
   allow the user to visit the given resource.

## RBAC

Role-based access control (**RBAC**) is an approach used to restrict access to certain parts of the system to only authorized users. The permissions to perform certain operations are assigned to only specific roles. Users of the system are assigned those roles, and through those assignments, they acquire the permissions needed to perform particular system functions. Since users are not assigned permissions directly, but only acquire them through the roles that have been assigned to them, management of individual user rights becomes a matter of simply assigning appropriate roles to a particular user.

### Creating roles with AccessControl

We created specific roles and define permissions on each role for accessing resources. The file with all roles is [here](https://github.com/danny00747/mean-stack-web-app/blob/master/server-side/controllers/roles.js "roles.js"). 

All roles and permissions were created using the **`Accesscontrol`** package, it provides some handy methods for creating roles and defining what actions can be performed by each role, the grant method is used to create a role while methods such as `readAny`, `updateAny`, `deleteAny`, etc… are called action attributes because they define what actions each role can perform on a resource. The resource, in this case, is profile. To keep our application simple and to the point, we defined minimal actions for each role.

Inheritance between roles can be achieved using the extend method, this allows a role to inherit all attributes defined on another role. The **`Accesscontrol`** package provides a plethora of features and if you want to dig deeper, there’s an in-depth official [documentation ](https://onury.io/accesscontrol/?api=ac "roles.js") available.

### Allow only users with certain roles access certain routes

```js
const { roles } = require('../roles')
 
exports.grantAccess = function(action, resource) {
 return async (req, res, next) => {
  try {
   const permission = roles.can(req.user.role)[action](resource);
   if (!permission.granted) {
    return res.status(401).json({
     error: "You don't have enough permission to perform this action"
    });
   }
   next()
  } catch (error) {
   next(error)
  }
 }
}
```

The **`grantAccess`** middleware, on the other hand, allows only users with certain roles access to the route. It takes two arguments action and resource, action will be a value such as `readAny`, `deleteAny`, etc.. this indicates what action the user can perform while resource represents what resource the defined action has permission to operate on e.g profile. The `roles.can(userRole)[action](resource)` method determines if the user’s role has sufficient permission to perform the specified action of the provided resource. 

## API documentation

You can read the full [**API reference**](https://danny00747.github.io/mean-stack-web-app/ "api doc") with lots of details, features and examples.  

## Postman

We used Postman to test our API routes. 

### Questions collection

<h1 align="center">
    <a><img width="600" height="270" src="https://github.com/danny00747/mean-stack-web-app/blob/master/server-side/public/images/questions-collection.PNG
" alt="questions collection" /></a>
</h1>

### Users collection

<h1 align="center">
    <a><img width="580" height="300" src="https://github.com/danny00747/mean-stack-web-app/blob/master/server-side/public/images/users-collection.PNG" alt="users collection" /></a>
</h1>

### Review collection

<h1 align="center">
    <a><img width="600" height="120" src="https://github.com/danny00747/mean-stack-web-app/blob/master/server-side/public/images/reviews-collection.PNG" alt="review collection" /></a>
</h1>


## Licence & Copyright

This project is licensed under the **MIT** License - see the [LICENSE](https://github.com/danny00747/mean-stack-web-app/blob/master/LICENSE "LICENSE") file for details.

© Daniel Olivier, EPHEC Louvain-la-Neuve