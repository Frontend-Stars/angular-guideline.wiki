## ChangeDetectionStrategy.Default
If you do project with big complexity you should avoid use "Default" strategy, because your components be do calculate for each async action.
![change detection hierarchy full tree](https://github.com/Frontend-Stars/angular-guideline/blob/main/docs/diagrams/change-detection-full.png)

## ChangeDetectionStrategy.OnPush
If you use strategy "OnPush" you should to know how this is work. "OnPush" strategy has specific.
Your components with this strategy should get parameters on inputs with new link for object data types if data has any changes. if told simply (immutable data).
![change detection hierarchy partial tree](https://github.com/Frontend-Stars/angular-guideline/blob/main/docs/diagrams/change-detection-partial.png)