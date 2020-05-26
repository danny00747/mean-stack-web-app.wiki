# Framework
- **Angular**

The entire frond side is built in Angular. We chose Angular over frameworks/libraries like Vuejs or React because there were lots of features and modules we needed that are built-in when working with Angular. With React or Vuejs we would have had to add them manually. 

Secondly working with angular meant that we had to write our code in Typescript which has some advantages such as optional static typing, classes, and interface, better code structuring and object-oriented programming techniques. 

- **Files structure**

The angular app has one module which means all components are in module.

```
src/
|   
└──app/
    |
    ├──components/ 
    |    |
    |    ├──all-users/
    |    |     |
    |    |     ├──all-questions/ 
    |    |     |      |
    |    |     |      ├──all-questions.component.css
    |    |     |      |
    |    |     |      ├──all-questions.component.html
    |    |     |      |
    |    |     |      ├──all-questions.component.spec.ts
    |    |     |      |
    |    |     |      └──all-questions.component.ts
    |    |     |
    |    |     ├──metrics/ 
    |    |     |      |
    |    |     |      ├──all-questions.component.css
    |    |     |      |
    |    |     |      ├──all-questions.component.html
    |    |     |      |
    |    |     |      ├──all-questions.component.spec.ts
    |    |     |      |
    |    |     |      └──all-questions.component.ts
    |    |     |
    |    |     ├──user-table/ 
    |    |     |      |
    |    |     |      ├──all-questions.component.css
    |    |     |      |
    |    |     |      ├──all-questions.component.html
    |    |     |      |
    |    |     |      ├──all-questions.component.spec.ts
    |    |     |      |
    |    |     |      └──all-questions.component.ts
    |    |     |
    |    |     ├──all-users.component.css 
    |    |     ├──all-users.component.html
    |    |     ├──all-users.component.spec.ts
    |    |     └──all-users.component.ts
    |    |   
    |    ├──dashboard/
    |    ├──home/
    |    ├──login/
    |    ├──nav-bar/
    |    ├──profile/
    |    ├──questions/
    |    ├──register/
    |    └──reviews/
    |
    ├──directives/ 
    |    |
    |    ├──add-class.directive.ts
    |    └──valid-input.directive.ts
    |
    ├──pipes/ 
    |    |
    |    ├──filter-logs.pipe.ts
    |    ├──filter.pipe.ts
    |    ├──replace.pipe.ts
    |    └──truncate.pipe.ts
    |
    ├──services/ 
    |    |
    |    ├──auth.service.ts
    |    ├──questions.service.ts
    |    ├──reviews.service.ts
    |    └──validate.service.ts
    |   
    └──app.component.css 
    |
    └──app.component.html 
    |
    └──app.component.ts 
    |
    └──app.module.ts
``` 




