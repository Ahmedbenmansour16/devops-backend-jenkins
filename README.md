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

## Configuration Jenkins

- Job : `devops-backend-maven`
- Definition finale : **Pipeline script from SCM**
- SCM : Git ; branche `*/main` ; Script Path : `Jenkinsfile`
- Outils Jenkins : JDK `JAVA_HOME`, Maven `M2_HOME`
- Etapes : `Checkout`, puis `Compile` avec la commande exacte `mvn compile`
- Manuel : bouton **Lancer un build**
- Periodique : `H/2 * * * *`, soit toutes les deux minutes
- Webhook : `githubPush()`, evenement GitHub `push`

Jenkins tourne dans une VM privee. Un relais Smee signe transfere les evenements du depot vers `/github-webhook/` sans rendre l'administration Jenkins publique. La VM, Jenkins et le service `jenkins-homework-webhook` doivent etre demarres pour recevoir les evenements.

Le planning reste actif tant que Jenkins fonctionne. Pour l'arreter, retirer la ligne `cron('H/2 * * * *')` du Jenkinsfile puis relancer une construction.
