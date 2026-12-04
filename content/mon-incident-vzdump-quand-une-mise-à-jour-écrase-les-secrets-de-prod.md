---
title: "Mon incident vzdump : quand une mise à jour écrase les secrets de prod"
date: 2026-12-04
category: administration-systeme
tags: [proxmox, lxc, sauvegarde, vzdump, deploiement, securite]
image: /assets/vzdump-incident.webp
description: "Un déploiement de routine écrase les secrets de prod..."
---

# Mon incident vzdump : quand une mise à jour écrase les secrets de prod

*Catégorie : Administration système · Tags : proxmox, lxc, sauvegarde, vzdump, deploiement, securite*

Cet article commence comme un chantier de routine et finit en récupération de secrets perdus. Tout est vrai, tout s'est passé entre le 20 et le 22 novembre 2026, et je le raconte surtout pour une raison : c'est la première fois qu'une sauvegarde dont je n'avais jamais vérifié la restauration m'a réellement sauvé la mise.

## Le contexte : une convention .env pas encore réelle

Sur Géomonkey, je venais d'adopter une convention propre pour les secrets :

- `.env` versionné avec des valeurs par défaut non secrètes (placeholders) ;
- `.env.local`, non versionné, portant les vraies valeurs sur chaque machine : le poste de dev et le conteneur applicatif de prod (CT 202).

Propre sur le papier. Sauf que sur le CT 202, cette convention était encore... théorique. Le `.env` du serveur contenait encore les vraies valeurs directement, et c'est lui qui venait d'être commité avec la nouvelle convention. Le jour du déploiement, le rituel a fait ce qu'il devait faire : mise à jour des fichiers, redéploiement. Et le `.env` réel, celui qui portait les secrets Stripe, le mot de passe de la boîte GMX, la clé de webhook, a été écrasé par la version "placeholder".

L'application est repartie. Les pages s'affichaient. Mais la prod tournait désormais avec des secrets vides.

## Le symptôme trompeur

Ce qui a pris le plus de temps, ce n'est pas la réparation, c'est le diagnostic. L'application ne plantait pas bruyamment : elle continuait de servir les pages, et seuls les usages des secrets échouaient. Un peu comme le mailer configuré en `null://` qui affiche « Message envoyé » alors que l'email est silencieusement jeté : les messages d'erreur mentent parfois mieux qu'ils ne disent la vérité.

Il a fallu croiser plusieurs indices avant de comprendre que les valeurs n'étaient tout simplement plus là.

## La sauvegarde qui sauve : vzdump

Sur mon Proxmox, chaque conteneur LXC est sauvegardé une fois par semaine avec vzdump, l'outil intégré. Le dump du CT 202 datait de la nuit du 22 novembre, soit **après** la rotation du mot de passe GMX du 20 novembre. Autrement dit : les secrets qu'il contenait étaient à jour.

La récupération tient en quelques étapes :

1. Repérer le dump : `vzdump-lxc-202-2026_11_22-01_00_20.tar.zst` sur l'hôte Proxmox ;
2. Extraire les fichiers `.env` et `.env.local` de l'archive du conteneur ;
3. Récupérer les valeurs secrètes perdues ;
4. Pousser les fichiers dans le conteneur avec `pct push 202 ...` (système de fichiers rootfs en lvmthin) ;
5. Relancer le service et vérifier les usages sensibles : webhook Stripe, messagerie IMAP, envoi d'emails.

Prod remise en ligne, secrets restaurés à l'identique. Total : une soirée.

## Ce que cet incident m'a appris

**Les sauvegardes ont une sémantique de fraîcheur.** Ce qui a sauvé la prod, ce n'est pas "avoir des sauvegardes", c'est le fait que le dump soit postérieur à la dernière rotation de secret. Une sauvegarde antérieure m'aurait rendu un ancien mot de passe, et je l'aurais découvert plus tard, dans un échec d'authentification IMAP bien plus déroutant. Depuis, je pense les rotations de secrets et les sauvegardes comme un même calendrier.

**Un secret écrasé est un incident silencieux.** Aucun monitoring ne vous dira "votre clé Stripe vient de devenir un placeholder". C'est pour ça que j'ai fini par ritualiser un réflexe simple : ne jamais laisser le `.env` du serveur porter de vraies valeurs. La convention "placeholders versionnés + `.env.local` par machine" est maintenant réellement en place sur le CT 202, et le déploiement vérifie par un diff de noms de variables (`git diff .env | grep -oE "^[+-][A-Z_]+"`) que rien de réel ne se perd au pull.

**Le déploiement n'est pas fini quand l'app répond.** C'est un thème récurrent de ce blog : les bugs qu'on ne rencontre qu'en conditions réelles vivent presque tous dans la dernière étape. Après un déploiement, il faut tester les choses qui utilisent des secrets : un don de test via le Dashboard Stripe, un envoi d'email réel, une connexion IMAP.

## Conclusion

Cet incident ne m'a rien coûté, et c'est exactement pour ça que je le raconte. La prochaine personne qui hésite entre "sauvegardes hebdo, on verra" et "sauvegardes hebdo + je sais restaurer" : ce qu'il manque à la première, c'est un dump assez récent, et le réflexe de vérifier ce que contient l'archive avant d'en avoir besoin. Moi, j'ai eu les deux par hasard. Le hasard, ça se remplace par une méthode.