# Task 01. Запуск стенда

Команда: `docker compose ps`

```text
NAME                   IMAGE                                                   COMMAND                  SERVICE       CREATED         STATUS                   PORTS
artifactory            releases-docker.jfrog.io/jfrog/artifactory-oss:latest   "/usr/local/bin/fips…"   artifactory   9 minutes ago   Up 9 minutes (healthy)   0.0.0.0:8081-8082->8081-8082/tcp, [::]:8081-8082->8081-8082/tcp
artifactory-postgres   postgres:16-alpine                                      "docker-entrypoint.s…"   postgres      9 minutes ago   Up 9 minutes (healthy)   5432/tcp
```
