# SonarQube Docker

Guia rapida para levantar SonarQube con Docker Compose.

## Requisitos
- Docker
- Docker Compose

## Levantar el servicio
Ejecuta en la carpeta del proyecto:

```bash
docker compose up -d
```

Abre el navegador en:
```
http://localhost:9000
```

Credenciales por defecto:
- usuario: admin
- contrasena: admin

## Recuperar contrasena de admin
Si olvidas la contrasena, abre una shell en la base de datos y ejecuta estos comandos:

```bash
docker compose exec db psql -U sonar -d sonar
UPDATE users SET crypted_password='100000$t2h8AtNs1AlCHuLobDjHQTn9XppwTIx88UjqUm4s8RsfTuXQHSd/fpFexAnewwPsO6jGFQUv/24DnO55hY6Xew==', salt='k9x9eN127/3e/hf38iNiKwVfaVk=', hash_method='PBKDF2', reset_password=true, user_local=true, active=true WHERE login='admin';
\q
docker compose restart sonarqube
```
