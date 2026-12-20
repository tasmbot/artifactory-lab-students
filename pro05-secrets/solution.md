
## Запрос с .netrc

````text
[ {
  "key" : "example-repo-local",
  "description" : "Example artifactory repository",
  "type" : "LOCAL",
  "url" : "http://localhost:8081/artifactory/example-repo-local",
  "packageType" : "Generic"
}, {
  "key" : "myapp-local",
  "description" : "",
  "type" : "LOCAL",
  "url" : "http://localhost:8081/artifactory/myapp-local",
  "packageType" : "Generic"
} ]
````

##  Ответьте письменно: какой из способов выбрали бы для CI-сервера и почему?

Я бы выбрал переменную окружения, значение которой подставляется их хранилища секретов. При хранении кредов в файле ~/.netrc эти учетные данные лежат в открытом виде на диске, это подходит только для локальной работы. 