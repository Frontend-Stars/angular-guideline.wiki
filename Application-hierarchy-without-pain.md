Simple diagram showing how dependency injection works in angular.
![diagram application hierarchy](https://github.com/Frontend-Stars/angular-guideline/blob/main/docs/diagrams/application-hierarchy.png)

## @Injectable({ provideIn: "root" })
it is better not to use services with the "provideIn: root" parameter, since if this service ultimately turns out to be a solution to which you will need to add context-dependent behavior, you will not be able to do this because of this I recommend using these services in extreme cases and only if they perform one specific task and nothing more.

Source:
* https://angular.io/guide/dependency-injection

