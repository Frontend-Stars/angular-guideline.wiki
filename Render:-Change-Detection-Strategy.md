## ChangeDetectionStrategy.Default
If you do project with big complexity you should avoid use "Default" strategy, because your components be do calculate for each async action.

Simple diagram show to you how to do change detection in this case (*):
![change detection hierarchy full tree](https://github.com/Frontend-Stars/angular-guideline/blob/main/docs/diagrams/change-detection-full.png)

## ChangeDetectionStrategy.OnPush
If you use strategy "OnPush" you should to know how this is work. "OnPush" strategy has specific.
Your components with this strategy should get parameters on inputs with new link for object data types if data has any changes. if told simply (immutable data).

Simple diagram show to you how to do change detection in this case (*):
![change detection hierarchy partial tree](https://github.com/Frontend-Stars/angular-guideline/blob/main/docs/diagrams/change-detection-partial.png)

_### (*) - but angular has one important feature, hooks (AfterContentChecked, AfterViewChecked, DoCheck) will be called in any case, no matter what strategy you use (you should be careful when using them)_

## If you only want to update one component when data changes
You will have to avoid zone.js for this