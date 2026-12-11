# Atelier DevSecOps avec Java — CCN / Master SDIA

Ce dossier accompagne la version « Sans Durée » de l’atelier. Les fichiers Java, XML et YAML sont extraits de son code LaTeX. Les variantes de correction sont reconstruites avec les modifications indiquées dans le TP.

## Démarrage (parties 1 à 5)

- Extraire l’archive et ouvrir uniquement le dossier `devsecops-java` dans IntelliJ IDEA comme projet Maven.
- Prérequis : Java 21, Maven 3.9+, Git et un compte GitHub.
- `mvn clean compile` compile le projet.
- `mvn spring-boot:run` démarre le serveur local ; arrêter avec Ctrl+C avant les tests.
- `mvn test` doit produire un échec attendu : `userCannotAccessAdmin` (403 attendu, 200 obtenu). Ne pas modifier le test.
- Initialiser Git uniquement dans `devsecops-java`, créer le dépôt de démonstration public vide et suivre les commandes du TP. Le workflow `devsecops.yml` contient les jobs `ci-tests` et `security-scan`.

## Compléments à utiliser progressivement

1. Partie 6 : sur la branche `fix/admin-access`, remplacer `src/main/java/ma/enset/devsecops/SecurityConfig.java` par le fichier du dossier `complements/partie-6` au même chemin relatif. Relancer `mvn clean verify` : les quatre tests doivent réussir.
2. Partie 7 : remplacer temporairement le `pom.xml` du projet par `complements/partie-7/pom.xml` (Commons Text 1.9, CVE-2022-42889), pousser la modification et observer Trivy. Restaurer ensuite le POM initial avec `pom.xml.corrige` (le renommer `pom.xml` lors de la copie). Ne pas déployer la version vulnérable.
3. Partie 8 : copier `complements/partie-8/.github/workflows/codeql.yml` dans `.github/workflows/` du projet. Ne pas activer en parallèle la configuration CodeQL par défaut.
4. Partie 9 : configurer les règles de protection de `main` dans l’interface GitHub, comme indiqué dans le TP ; elles ne sont pas définies par un fichier de configuration local.

## Points de vigilance

- N’envoyer sur GitHub que le dossier `devsecops-java`, pas les compléments. Ne pas publier de véritables secrets ni de données réelles.
- Les tests utilisent des identités simulées par MockMvc, sans compte réel. Le serveur local utilise l’authentification HTTP Basic ; aucun fichier application.properties n’est nécessaire dans le TP.
- Les versions et références des actions sont celles de l’atelier, sans mise à jour silencieuse.
- Les fichiers XML et YAML ont été vérifiés syntaxiquement. Maven n’est pas installé dans l’environnement de préparation de l’archive : les compilations, tests Java et exécutions GitHub Actions restent à vérifier. Les résultats Trivy dépendent notamment de la disponibilité des bases de vulnérabilités.
