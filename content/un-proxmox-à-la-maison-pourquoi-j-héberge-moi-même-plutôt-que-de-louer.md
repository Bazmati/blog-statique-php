---
title: "Mon incident vzdump : quand une mise à jour écrase les secrets de prod"
date: 2026-12-04
category: administration-systeme
tags: [proxmox, lxc, sauvegarde, vzdump, deploiement, securite]
image: /assets/proxmox-autohebergement.webp
description: "Un déploiement de routine écrase les secrets de prod..."
---

# Un Proxmox à la maison : pourquoi j'héberge moi-même plutôt que de louer

*Catégorie : Administration système · Tags : proxmox, lxc, auto-hebergement, debian, sysadmin*

Sur ce blog, je parle beaucoup de Géomonkey, la plateforme Symfony que j'ai développée pour une association. Mais tout ce code tourne quelque part : pas sur un VPS loué à l'heure, ni sur un Paas à la mode. Sur un serveur, chez moi, sous l'escalier. Cet article raconte pourquoi, et ce que ça coûte vraiment.

## L'architecture en quatre conteneurs

Mon hyperviseur est un Proxmox VE, qui héberge quatre conteneurs LXC Debian :

- **CT 200** : reverse proxy nginx, terminaison TLS sur le port 443, qui route vers les autres conteneurs ;
- **CT 201** : ce blog, un site statique (nginx seul, rien d'autre à dire) ;
- **CT 202** : l'application Symfony (nginx + PHP-FPM 8.4) ;
- **CT 203** : le serveur PostgreSQL.

Un conteneur par rôle, un seul point d'entrée TLS. Le jour où je veux reconstruire la base, je reconstruis la base : le proxy et le blog continuent de répondre pendant ce temps. Le jour où je veux déplacer l'app, je déplace l'app : le certificat reste sur le 200, rien ne bouge côté DNS. Cette isolation n'est pas de la coquetterie d'architecte, c'est ce qui m'a permis de dormir pendant les gros déploiements.

Pourquoi LXC plutôt que des VM complètes ? Parce qu'un conteneur partage le noyau de l'hôte : pas d'invité à booter, une empreinte mémoire de quelques dizaines de Mo, et surtout une sauvegarde en un seul fichier. Pour des services Linux sur du Linux, c'est le bon rapport simplicité/poids.

## Pourquoi pas un VPS ?

La question honnête : un VPS à 5 € par mois, ça existe, et ça fonctionne. Mon calcul n'est pas purement économique. Mais faisons-le quand même, grossièrement :

- Un VPS correct (2 vCPU, 4 Go de RAM, un vrai disque) : **environ 10 à 15 €/mois**, soit 120 à 180 €/an ;
- Quatre services équivalents chez un hébergeur : nettement plus ;
- Ma machine : du matériel que je possédais déjà, quelques dizaines d'euros d'électricité par an, et un disque de sauvegarde.

À cela s'ajoute ce qu'un hébergeur ne facture pas mais que je valorise beaucoup : la latence. Je suis administrateur du bus. Je peux ouvrir une console sur le CT 202 en dix secondes, lancer un `php bin/console`, tester une requête SQL en direct sur le 203, sans passer par un tunnel SSH, sans quota, sans "instance limit reached".

## Ce que l'auto-hébergement m'a appris

C'est le vrai argument, et il rejoint le fil de ce blog : après douze ans de terrain industriel puis une reprise d'études pour devenir développeur, je considère qu'on ne comprend vraiment une stack que lorsqu'on l'exploite soi-même. Héberger Géomonkey chez moi m'a obligé à apprendre :

- **TLS et reverse proxy** : certificats, renouvellement, terminaison ;
- **Supervision et mises à jour** : j'ai d'ailleurs détaillé ma méthode en trois étages pour garder ces quatre Debian à jour sans y passer mes soirées (unattended-upgrades, y compris pour le dépôt sury.org qui fournit PHP) ;
- **Sauvegardes sérieuses** : un vzdump hebdomadaire de chaque conteneur, et j'ai eu l'occasion de vérifier que ça sert vraiment (ce sera l'objet du prochain article) ;
- **Gestion des secrets** : qui vit dans quel `.env`, ce qui est versionné, ce qui ne le sera jamais.

Un développeur qui a déjà remis un serveur en prod à 23 h sait des choses sur HTTP, les logs et les permissions qu'aucun tutoriel ne raconte.

## Ce qu'il faut accepter en échange

Soyons honnêtes, ce choix a un prix qui n'est pas en euros :

- **Ma box est mon SPOF.** Quand la fibre relâche, tout relâche. Les sites sont down, point.
- **L'électricité peut couper.** Pour une asso, c'est acceptable ; pour un service avec un SLA, ça ne le serait pas.
- **Il faut une discipline de sauvegarde.** Sans ça, l'auto-hébergement est la pire des idées : le jour du crash, il ne reste rien.
- **Le matos vieillit chez vous.** Un disque meurt, un ventilateur s'encrasse : c'est vous le datacenter.

## Conclusion

Auto-héberger, ce n'est pas refuser le cloud par principe, c'est choisir où placer la complexité. Pour des projets de la taille de Géomonkey (une asso, quelques centaines de visites), le cloud ajoute du coût et de l'indirection sans régler mes vrais problèmes. Chez moi, le coût marginal est quasi nul, la latence d'administration est de dix secondes, et chaque incident est une leçon qui va directement dans mes articles.

Et parfois, la leçon vient du backup lui-même : c'est ce que raconte le prochain article, où une mise à jour a écrasé les secrets de production, et où le vzdump hebdomadaire a sauvé la mise.