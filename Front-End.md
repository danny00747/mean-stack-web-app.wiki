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
    |    |     |      ├──all-questions.component.html
    |    |     |      ├──all-questions.component.spec.ts
    |    |     |      └──all-questions.component.ts
    |    |     |
    |    |     ├──metrics/ 
    |    |     |      |
    |    |     |      ├──all-questions.component.css
    |    |     |      ├──all-questions.component.html
    |    |     |      ├──all-questions.component.spec.ts
    |    |     |      └──all-questions.component.ts
    |    |     |
    |    |     ├──user-table/ 
    |    |     |      |
    |    |     |      ├──all-questions.component.css
    |    |     |      ├──all-questions.component.html
    |    |     |      ├──all-questions.component.spec.ts
    |    |     |      └──all-questions.component.ts
    |    |     |
    |    |     ├──all-users.component.css 
    |    |     ├──all-users.component.html
    |    |     ├──all-users.component.spec.ts
    |    |     └──all-users.component.ts
    |    |   
    |    ├──dashboard/
    |    |     |
    |    |     ├──charts/ 
    |    |     |      |
    |    |     |      ├──charts.component.css
    |    |     |      ├──charts.component.html
    |    |     |      ├──charts.component.spec.ts
    |    |     |      └──charts.component.ts
    |    |     |
    |    |     ├──dashboard.component.css 
    |    |     ├──dashboard.component.html
    |    |     ├──dashboard.component.spec.ts
    |    |     └──dashboard.component.ts
    |    |     
    |    ├──home/
    |    |     |
    |    |     ├──home.component.css 
    |    |     ├──home.component.html
    |    |     ├──home.component.spec.ts
    |    |     └──home.component.ts
    |    |     
    |    ├──login/
    |    |     |
    |    |     ├──login.component.css 
    |    |     ├──login.component.html
    |    |     ├──login.component.spec.ts
    |    |     └──login.component.ts
    |    |     
    |    ├──nav-bar/
    |    |     |
    |    |     ├──min-nav-bar/ 
    |    |     |      |
    |    |     |      ├──min-nav-bar.component.css
    |    |     |      ├──min-nav-bar.component.html
    |    |     |      ├──min-nav-bar.component.spec.ts
    |    |     |      └──min-nav-bar.component.ts
    |    |     |
    |    |     ├──navbar.component.css 
    |    |     ├──navbar.component.html
    |    |     ├──navbar.component.spec.ts
    |    |     └──navbar.component.ts
    |    |     
    |    ├──profile/
    |    |     |
    |    |     ├──profile.component.css 
    |    |     ├──profile.component.html
    |    |     ├──profile.component.spec.ts
    |    |     └──profile.component.ts
    |    |  
    |    ├──questions/
    |    |     |
    |    |     ├──results/ 
    |    |     |      |
    |    |     |      ├──results.component.css
    |    |     |      ├──results.component.html
    |    |     |      ├──results.component.spec.ts
    |    |     |      └──results.component.ts
    |    |     |
    |    |     ├──questions.component.css 
    |    |     ├──questions.component.html
    |    |     ├──questions.component.spec.ts
    |    |     └──questions.component.ts
    |    | 
    |    ├──register/
    |    |     |
    |    |     ├──register.component.css 
    |    |     ├──register.component.html
    |    |     ├──register.component.spec.ts
    |    |     └──register.component.ts
    |    |  
    |    └──reviews/
    |    |     |
    |    |     ├──reviews.component.css 
    |    |     ├──reviews.component.html
    |    |     ├──reviews.component.spec.ts
    |    |     └──reviews.component.ts
    |    |  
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




