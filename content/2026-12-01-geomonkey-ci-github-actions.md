

---
title: "Géomonkey — CI GitHub Actions : le récit des 40 erreurs Twig et du piège .gitignore"
date: 2026-12-01
description: 430 tests verts en local, un badge rouge à chaque push. Récit complet de la mise au vert de l'intégration continue : scripts sans environnement, KERNEL_CLASS égaré, force=true qui écrase tout, clés Turnstile, et le message d'erreur qui mentait.
category: Développement web
tags: symfony, geomonkey, github-actions, ci, phpunit, gitignore, twig, importmap, qualite
image: assets/ci-github-actions-verte.jpg
image_alt: Illustration : terminal stylisé affichant une pipeline GitHub Actions avec des étapes vertes en cascades et une coche finale, sur fond sombre aux accents verts
---

## Le badge rouge qu'on ne regarde plus

Mon dépôt GitHub affichait 430 tests verts, en local, sur mon poste. Et une intégration continue qui affichait un badge rouge à chaque push. Pendant des semaines, j'ai déployé avec mon rituel maison pendant que la CI disait l'inverse, sans que personne d'autre que moi ne le voie. Pour un projet qui se veut une vitrine, un badge rouge permanent sur le README, c'est une blessure ouverte : tout visiteur qui clique sur le dépôt voit un projet « cassé » alors qu'il tourne en production. Il fallait la rendre verte. Voici le récit complet, piège par piège.

## Le workflow tient en dix lignes, pas le chemin

Le fichier `tests.yml` n'a rien d'exotique : un conteneur PostgreSQL en service, PHP 8.4 via l'action shivammathur, `composer install`, création de la base de test, mise à jour du schéma Doctrine, puis `phpunit -c phpunit.dist.xml`. C'est le workflow type de la documentation Symfony. Mais chaque étape a trouvé une façon originale d'échouer, et chaque échec m'a appris quelque chose que je n'aurais pas appris autrement.

## Piège 1 : les scripts qui n'ont pas d'environnement

Premier échec, dès le `composer install`. Chez moi, l'installation déclenche les auto-scripts de Symfony qui vérifient la configuration. Dans un runner CI, pas de `.env`, pas de variables : le script explose avant même d'avoir installé quoi que ce soit.

Le réflexe du débutant serait de bricoler un `.env` à chaque run. Le bon réflexe :

```bash
composer install --no-scripts
```

La CI n'a pas à valider la config, elle a à faire tourner les tests. Discipline à retenir : chaque étape du workflow doit faire une seule chose, et ne pas hériter des réflexes du poste de travail.

## Piège 2 : le KERNEL_CLASS que personne ne définissait

Deuxième symptôme : 95 tests en erreur avec un message qui décourage (« set the KERNEL_CLASS env var »), alors qu'en local tout passait. La raison est fine : mon `phpunit.xml` local définit `KERNEL_CLASS`, mais il est gitignoré, et le fichier versionné `phpunit.dist.xml` ne le définissait pas. La CI exécutait le dist, sans Kernel.

```xml
<env name="KERNEL_CLASS" value="App\Kernel"/>
```

Une ligne dans la section `<php>` du dist règle l'affaire. Mais la leçon va plus loin : le fichier de config des tests qui tourne en CI doit être exactement celui qui tourne en local. Deux fichiers divergents, c'est deux vérités différentes sur ce que « les tests passent » veut dire. J'ai depuis supprimé le xml local : le dist est la seule référence.

## Piège 3 : la variable qui écrasait tout, en silence

Celui-ci m'a coûté une soirée. Des erreurs d'authentification PostgreSQL avec un utilisateur « UTILISATEUR » et un mot de passe « MOTDEPASSE », les chaînes génériques de mon `.env.local.example`. Qui parlait de ces valeurs nulle part dans le code ?

La réponse, greppée après coup : une ligne copiée depuis l'exemple officiel dans `phpunit.dist.xml` :

```xml
<server name="DATABASE_URL" value="..." force="true"/>
```

Avec `force=true`, cette variable écrase tout, y compris ce que `.env.test` définit, avant même le bootstrap. Une ligne de config héritée d'un exemple, et toute la chaîne d'environnement devient un mensonge. J'en ai tiré une règle que j'applique depuis à tout projet Symfony : **toute valeur mystérieuse en environnement de test se grepe d'abord dans phpunit.dist.xml.** Le coupable est presque toujours une ligne `force=true` oubliée.

## Piège 4 : les clés Turnstile absentes du runner

Une famille plus classique : mes tests d'inscription rendent un formulaire protégé par Cloudflare Turnstile, qui exige une clé de site. En local, tout était dans le `.env` ; en CI, rien. Fix : ajouter les clés dans le dist en `<server>`, avec les clés de test officielles de Cloudflare, celles qui passent toujours. Ce sont des valeurs non secrètes par nature : il n'y a aucune raison de les cacher à la CI.

## Piège 5 : les 40 erreurs Twig et le message qui mentait

Le plus intéressant pour la fin. Une quarantaine de tests de rendu échouaient uniquement en CI, avec une exception Twig :

```
Circular reference detected for "app.js"
```

Un message qui vous envoie sur une fausse piste pendant des heures : on cherche la dépendance circulaire, on réorganise l'importmap, on ne trouve rien.

La vérité était dans la chaîne d'exceptions, au niveau du « Caused by » :

```
Unable to find asset ./vendor/bootstrap/js/bootstrap.bundle.min.js
```

Le fichier n'existait pas dans le runner. Mon `.gitignore` excluait `assets/vendor/`, et ce dossier contenait un bundle Bootstrap auto-hébergé, chargé par chemin relatif dans `app.js`, hors importmap. En local tout passait parce que les fichiers étaient là, installés un jour, jamais versionnés. La CI jouait le dépôt tel qu'un contributeur externe le recevrait, et elle disait la vérité : il manquait quelque chose au dépôt.

Le « Circular reference detected » était le message leurre, un symptôme de contournement du vrai problème. Fix en deux temps : le `.gitignore` passe à `/assets/vendor/*` avec exceptions explicites pour les bundles réellement versionnés (`!assets/vendor/bootstrap/`, `!assets/vendor/fullcalendar/`), et le workflow gagne une étape :

```bash
php bin/console importmap:install --env=test
```

Au passage, la commande s'appelle bien `importmap:install` : « importmap:download » n'existe pas, la doc de Symfony n'est pas toujours celle qu'on croit avoir lue.

La leçon dépasse le cas : quand un message d'erreur vous envoie dans une direction stérile, lisez la chaîne complète, jusqu'au « Caused by » le plus profond. Et une CI propre n'est pas un luxe de grande entreprise : c'est le seul garant que votre dépôt, tel qu'un inconnu le clonerait, fonctionne.

## Vert

Au bout de la route : 433 tests verts en CI, badge vert sur le README, et un rituel changé. Aujourd'hui, un push qui casse un test ne se déploie pas, pas parce que je suis discipliné, mais parce que la machine l'empêche. Pour un développeur solo qui code parfois le soir, c'est exactement le garde-fou qui remplace le relecteur qu'on n'a pas.

Trois règles à emporter pour qui attaque sa première CI sur un projet Symfony :

1. **Une seule config de tests, versionnée**, identique en local et en CI
2. **Toute valeur mystérieuse en test se grepe** avant de se deviner
3. **Lisez les « Caused by » jusqu'au bout**, le message de tête est parfois un menteur

Le code du workflow est dans le dépôt, et l'application qu'il protège est en production sur www.geomonkey.fr.