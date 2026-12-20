
## Верная сумма

````text
  % Total    % Received % Xferd  Average Speed  Time    Time    Time   Current
                                 Dload  Upload  Total   Spent   Left   Speed
  0      0   0      0   0      0      0      0                              0100    957   0    731 100    226   8432   2607                              0100    957   0    731 100    226   8423   2604                              0100    957   0    731 100    226   8419   2602                              0
{
  "repo" : "myapp-local",
  "path" : "/myapp/1.0.1-checked/myapp-1.0.1.tar.gz",
  "created" : "2026-12-20T09:56:56.679Z",
  "createdBy" : "admin",
  "downloadUri" : "http://localhost:8081/artifactory/myapp-local/myapp/1.0.1-checked/myapp-1.0.1.tar.gz",
  "mimeType" : "application/x-gzip",
  "size" : "226",
  "checksums" : {
    "sha1" : "a095da8b1b72ef0d56bd70fe1b1ebf9b388e2959",
    "md5" : "4ef1830c731c8eee33641378f8f658ae",
    "sha256" : "140b9b0be2c2717510ade98c8a600a1577eba69a07361c5430c94c0ac5436c6d"
  },
  "originalChecksums" : {
    "sha256" : "140b9b0be2c2717510ade98c8a600a1577eba69a07361c5430c94c0ac5436c6d"
  },
  "uri" : "http://localhost:8081/artifactory/myapp-local/myapp/1.0.1-checked/myapp-1.0.1.tar.gz"
}
HTTP-код: 201

````

## Неверная сумма

````text
  % Total    % Received % Xferd  Average Speed  Time    Time    Time   Current
                                 Dload  Upload  Total   Spent   Left   Speed
  0      0   0      0   0      0      0      0                              0100    774   0    548 100    226   2946   1215                              0100    774   0    548 100    226   2945   1214                              0100    774   0    548 100    226   2945   1214                              0
{
  "errors" : [ {
    "status" : 409,
    "message" : "Checksum policy 'LocalRepoChecksumPolicy: CLIENT' rejected the artifact 'myapp-local:myapp/1.0.1-checked/myapp-1.0.1.tar.gz'. Checksums info: ChecksumsInfo{checksums={SHA-1=ChecksumInfo{type=SHA-1, original='null', actual='a095da8b1b72ef0d56bd70fe1b1ebf9b388e2959'}, MD5=ChecksumInfo{type=MD5, original='null', actual='4ef1830c731c8eee33641378f8f658ae'}, SHA-256=ChecksumInfo{type=SHA-256, original='0000', actual='140b9b0be2c2717510ade98c8a600a1577eba69a07361c5430c94c0ac5436c6d'}}}"
  } ]
}
HTTP-код: 409

````
