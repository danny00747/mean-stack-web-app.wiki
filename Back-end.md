

<table>
  <thead>
    <tr>
      <th><a href="#installation">Install</a></th>
      <th><a href="#Packages Overview">Packages</a></th>
      <th><a href="#File Structure">File Structure</a></th>
      <th><a href="#REST API">REST API</a></th>
      <th><a href="#Features">Features</a></th>
      <th><a href="#Authentication">Authentication</a></th>
      <th><a href="#RBAC">RBAC</a></th>
      <th><a href="#Documentation">Documentation</a></th> 
      <th><a href="#License">License</a></th> 
   </tr>
  </thead>
</table>

## Installation

with [**npm**](https://www.npmjs.com/package/accesscontrol): `npm i accesscontrol --save`  
with [**yarn**](https://yarn.pm/accesscontrol): `yarn add accesscontrol`

## Packages Overview

```js
const AccessControl = require('accesscontrol');
// or:
// import { AccessControl } from 'accesscontrol';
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

## Documentation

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