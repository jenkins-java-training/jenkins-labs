# Livraison continue CD (publication d’un image Docker)

## Prérequis :
- Compte Docker Hub : Créez un compte sur Docker Hub : https://hub.docker.com/
- Dépôt Docker Hub : Créez un nouveau dépôt Docker pour stocker vos images (nommez-le
par exemple my-maven-app).
- Générer un token Docker Hub : Suivez les étapes ci-dessous pour générer un token d'accès.
- Token GitHub : Si vous travaillez avec un dépôt privé, assurez-vous d'avoir un token GitHub
pour les accès.
## Générer un token Docker Hub

1. Connectez-vous à votre compte Docker Hub.
2. Allez dans votre profil en cliquant sur votre avatar en haut à droite, puis sélectionnez Account
Settings.
3. Dans le menu de gauche, cliquez sur Security.
4. Dans la section Access Tokens, cliquez sur New Access Token.
5. Donnez un nom à votre token (par exemple : Jenkins-Token).
6. Choisissez le niveau d'accès que vous souhaitez (généralement Read/Write pour permettre le push
des images).
7. Cliquez sur Generate.
8. Copiez le token généré, car vous ne pourrez plus le voir par la suite. Utilisez ce token pour vous
connecter à Docker Hub dans Jenkins.

## Étape 1 : Créer un nouveau job Jenkins
- Depuis l'interface Jenkins, cliquez sur New Item.
- Sélectionnez Freestyle Project, nommez votre job (ex: Build-and-Push-Docker-Image), puis cliquez
sur OK.

## Étape 2 : Configurer le déclencheur automatique du nouveau job
- Dans la section Build Triggers, cochez Build after other projects are built.
- Dans le champ qui apparaît, entrez le nom du premier job (celui qui build le projet
Maven), par exemple : Maven-Docker-GitHub-Build.

## Étape 3 : Injecter des variables d'environnement pour Docker Hub
- Allez dans la section Build Environment et cochez Inject environment variables to the build
process.
- Dans le champ Properties Content, ajoutez les deux variables Docker :

  ```
  DOCKER_LOGIN=your-docker-username
  DOCKER_PASS=your-docker-token
  ```

  ## Étape 4 : Ajouter le script Shell pour builder et pousser l'image Docker
- Dans la section Build, cliquez sur Add build step et sélectionnez Execute shell.
- Ajoutez le script suivant dans le champ de commande Shell :

```
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
export PATH=$JAVA_HOME/bin:/usr/bin:/bin
# Construire l'image Docker avec le BUILD_NUMBER de Jenkins
./mvnw spring-boot:build-image   -Dspring-boot.build-image.imageName=<docker-id>/spring-petclinic:$BUILD_NUMBER
# Se connecter à Docker Hub en utilisant le token d'accès
docker login -u $DOCKER_LOGIN -p $DOCKER_PASS
# Pousser l'image sur Docker Hub
docker push <docker-id>/spring-petclinic:$BUILD_NUMBER
```
Remplacez <docker-id> par votre identifiant Docker Hub.
La commande utilisee construit directement l'image Docker à partir de l'application Spring Boot, sans Dockerfile.

## Étape 5 : Exécuter et tester le pipeline
- Une fois tout configuré, un build du premier job (le build Maven) déclenchera
automatiquement le deuxième job.
- Vérifiez dans les logs de console que l'image Docker est construite et poussée avec succès sur
Docker Hub.

## Résultats attendus :
- Build réussi : L'image Docker est générée avec le tag correspondant au numéro de build
($BUILD_NUMBER).
- Image poussée sur Docker Hub : L'image est disponible dans votre dépôt Docker Hub avec le
bon tag.
