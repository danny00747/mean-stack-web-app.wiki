

<table>
  <thead>
    <tr>
      <th><a href="#installation">Install</a></th>
      <th><a href="#Packages Overview">Packages</a></th>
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

For the backend side of this MEAN web application, before anything else, you need to make sure you have node or yarn, nodemon installed and others packages that i will get to in a min. 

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

### File Structure

Define roles and grants one by one.

### REST API

Check role permissions for the requested resource and action, if granted; respond with filtered attributes.


## Features

You can create/define roles simply by calling `.grant(<role>)` or `.deny(<role>)` methods on an `AccessControl` instance.  

## Authentication

[CRUD][crud] operations are the actions you can perform on a resource. 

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