![diagram application hierarchy](https://github.com/Frontend-Stars/angular-guideline/blob/main/docs/diagrams/application-hierarchy.png)

## @Injectable({ provideIn: "root" })
лучше не использовать сервисы с "provideIn: root" параметром так как если этот сервис в итоге окажется решением в которое нужно будет добавить поведения зависимое от контекста вы не сможете это сделать из-за этого рекомендую использовать данные сервисы в крайних случаях и только если они выполняют одну конкретную задачу и не более того

