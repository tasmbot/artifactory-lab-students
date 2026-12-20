
## Загрузка от developer

````text
{
  "repo" : "myapp-local",
  "path" : "/developer-test/test.txt",
  "created" : "2026-12-20T10:42:43.113Z",
  "createdBy" : "developer",
  "downloadUri" : "http://localhost:8081/artifactory/myapp-local/developer-test/test.txt",
  "mimeType" : "text/plain",
  "size" : "5",
  "checksums" : {
    "sha1" : "4e1243bd22c66e76c2ba9eddc1f91394e57f9f83",
    "md5" : "d8e8fca2dc0f896fd7cb4cb0031ba249",
    "sha256" : "f2ca1bb6c7e907d06dafe4687e579fce76b37e4e93b7605022da52e6ccc26fd2"
  },
  "originalChecksums" : {
    "sha256" : "f2ca1bb6c7e907d06dafe4687e579fce76b37e4e93b7605022da52e6ccc26fd2"
  },
  "uri" : "http://localhost:8081/artifactory/myapp-local/developer-test/test.txt"
}
HTTP 201

````

## Проверка запрета удаления

````text
{
  "errors" : [ {
    "status" : 403,
    "message" : "Artifact deletion error: Not enough permissions to delete/overwrite all artifacts under 'myapp-local/developer-test/test.txt' (user: 'developer' needs DELETE permission)."
  } ]
}
HTTP 403

````
