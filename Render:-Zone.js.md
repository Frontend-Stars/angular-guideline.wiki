the meaning of the zone is quite simple. It's monkey patching default events and async function for add ability save context.
Angular 2 use Zone.js for run search changes in components.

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