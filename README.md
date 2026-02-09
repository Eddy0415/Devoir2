# Devoir 2 – Implémentation d’un Servlet Java avec Apache Tomcat

## Auteur

**Edmond Cham**\
Matricule : 231071

---

## Description du projet

Ce projet a pour objectif de démontrer l’implémentation complète d’un **Servlet Java** en utilisant l’API **Jakarta Servlet** et le serveur **Apache Tomcat 11**. Il couvre toutes les étapes nécessaires : configuration de l’environnement, compilation manuelle du servlet, déploiement dans Tomcat et vérification via un navigateur web et les logs du serveur.

Le projet est divisé en deux parties distinctes :

- **Devoir2** : projet Java développé et compilé avec VS Code
- **ServletApp** : application web déployée dans Apache Tomcat

---

## Technologies utilisées

- Java (JDK compatible Jakarta)
- Jakarta Servlet API
- Apache Tomcat 11.0.18
- VS Code
- Navigateur web

---

## Organisation des fichiers

### Projet VS Code – `Devoir2`

Ce dossier contient :

- le code source du servlet `HelloServlet.java`
- la configuration du classpath
- la compilation manuelle du servlet

Ce projet est utilisé uniquement pour le **développement et la compilation**.

---

### Application web Tomcat – `ServletApp`

Chemin de déploiement :

```
C:\Apache\apache-tomcat-11.0.18\webapps\ServletApp
```

Structure :

```
ServletApp/
│── index.html
│── WEB-INF/
│   └── classes/
│       └── HelloServlet.class
```

- `index.html` : page HTML de départ
- `WEB-INF/classes` : contient les classes Java compilées
- `HelloServlet.class` : servlet chargé et exécuté par Tomcat

---

## Mise en place et déploiement

### 1. Configuration de Tomcat

- Définition de la variable d’environnement `CATALINA_HOME`
- Ajout de `%CATALINA_HOME%\bin` à la variable `PATH`
- Vérification du fonctionnement du serveur via :

```
http://localhost:8080
```

---

### 2. Ajout de la bibliothèque Servlet

La bibliothèque **Jakarta Servlet API** (`servlet-api.jar`) a été ajoutée depuis :

```
%CATALINA_HOME%\lib
```

Cette bibliothèque est indispensable pour compiler une servlet.

---

### 3. Compilation du servlet

La compilation du fichier `HelloServlet.java` est réalisée manuellement avec la commande suivante :

```
javac -cp servlet-api.jar HelloServlet.java
```

Cette commande génère le fichier `HelloServlet.class`.

---

### 4. Déploiement dans Tomcat

- Création du dossier `ServletApp` dans `webapps`
- Placement du fichier `HelloServlet.class` dans :

```
ServletApp/WEB-INF/classes
```

- Démarrage du serveur Tomcat avec `startup.bat`

Tomcat détecte automatiquement l’application et la déploie.

---

## Fonctionnement du servlet

Le servlet est accessible à l’adresse suivante :

```
http://localhost:8080/ServletApp/hello
```

- Il traite les requêtes **HTTP GET**
- Il renvoie une réponse **HTTP** contenant du **HTML**
- La page affichée contient un message de bienvenue

---

## Résultats et validation

- L’application est correctement déployée
- Le navigateur affiche la page générée par la servlet
- Le message "Hello Edmond Cham" est visible
- Le code de retour HTTP est **200 OK**

Les logs de Tomcat confirment :

- le bon mapping de l’URL `/hello`
- l’exécution correcte de la servlet
- l’absence d’erreurs de déploiement

---

## Conclusion

Ce devoir démontre :

- la compréhension du modèle **Servlet Java**
- la distinction entre code source et code déployé
- l’utilisation correcte d’Apache Tomcat comme **servlet container**
- la gestion manuelle de la compilation et du déploiement

L’application est fonctionnelle, correctement déployée et accessible via un navigateur web, validant l’ensemble des objectifs demandés.

