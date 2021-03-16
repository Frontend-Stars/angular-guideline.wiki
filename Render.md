# Table of contents
* [Change Detection Strategy](https://github.com/Frontend-Stars/angular-guideline/wiki/Render#change-detection-strategy)
* [Zone.js](https://github.com/Frontend-Stars/angular-guideline/wiki/Render#zonejs)
* [Performance Checklist](https://github.com/Frontend-Stars/angular-guideline/wiki/Render#performance-checklist)

# Change Detection Strategy

## ChangeDetectionStrategy.Default
If you do project with big complexity you should avoid use "Default" strategy, because your components be do calculate for each async action.

Simple diagram show to you how to do change detection in this case (*):
![change detection hierarchy full tree](https://github.com/Frontend-Stars/angular-guideline/blob/main/docs/diagrams/change-detection-full.png)

## ChangeDetectionStrategy.OnPush
If you use strategy "OnPush" you should to know how this is work. "OnPush" strategy has specific.
Your components with this strategy should get parameters on inputs with new link for object data types if data has any changes. if told simply (immutable data).

Simple diagram show to you how to do change detection in this case (*):
![change detection hierarchy partial tree](https://github.com/Frontend-Stars/angular-guideline/blob/main/docs/diagrams/change-detection-partial.png)

_(*) - but angular has one important feature, hooks (AfterContentChecked, AfterViewChecked, DoCheck) will be called in any case, no matter what strategy you use (you should be careful when using them)_

## If you only want to update one component when data changes
You will have to avoid zone.js for this

# Zone.js
Goal of zone.js is quite simple. It's monkey patching default events and async function for add ability save context.
Angular 2 use Zone.js for run change detection to components.

But you should always think when create new component how many async action do your component and if you have many async action you should move this async action to out of zone.

example:
```
constructor(
  private zone: NgZone
) {}

ngOnInit(): void {
  this.zone.runOutsideAngular(() => { /* async code here */ });
}
```

_more detail about zone.js you can find to link below._

Sources:
* [zone.js repo](https://github.com/angular/angular/tree/master/packages/zone.js)

# Performance Checklist
1. Use `ChangeDetectionStrategy.OnPush` for components with immutable data.
2. Write pure pipes and use trackBy for print collection
3. Do all mapping data out of template layer.

Sources:
* https://medium.com/@ghoul.ahmed5/pure-vs-impure-pipe-in-angular-2152cf073e4d
* https://angular.io/guide/pipes
* https://netbasal.com/angular-2-improve-performance-with-trackby-cc147b5104e5
* https://angular.io/api/common/NgForOf