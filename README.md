# Backend Spring Boot - Pipeline Jenkins Maven

Devoir DevOps : Git -> Jenkins -> Checkout -> Maven Compile -> SUCCESS.

## Origine

Backend pedagogique fourni par Alaa RAMI / ESPRIT :
https://github.com/Alaa-Rami/DevOps-AppGestionDesProjets
Commit source : 840c2ff0f914d17c301efc63e7b8add9f65cc3c8.
Le repertoire backend/src et son pom.xml sont conserves. Le frontend et la copie imbriquee backend/backend ne font pas partie de ce devoir.

## Compilation

JDK 21 (compilation cible Java 17) et Maven configure dans Jenkins.

```sh
mvn compile
```

La compilation ne demarre pas Spring Boot et ne necessite pas de serveur MySQL.
