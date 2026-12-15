---
title: Projet pour s'entraîner - Site de gestion d'événements
subtitle: API REST, Symfony, Vue.js, Client-Serveur
layout: tutorial
lang: fr
---

## Sujet - Site de gestion d'événements

Ce document propose un sujet de projet libre pour s'entraîner à l'évaluation finale (en Janvier) portant sur les notions abordées au [TD4]({{site.baseurl}}/tutorials/tutorial4) et dans [les TDs de Vue.JS](https://matthieu-rosenfeld.github.io/). Ce projet s'intéressera au développement de **deux applications** qui vont communiquer entre elles en utilisant les différentes technologies que nous avons abordées pendant ce cours : **Symfony**, **API Platform** et **Vue.js**.

**Ce projet est totalement optionnel et n'est pas noté**. Il s'agit seulement d'un projet pour s'entraîner. Vous pouvez le faire seul ou en groupe. Vous n'êtes aussi pas obligé d'implémenter tout ce qui est demandé. Vous pouvez aussi adapter et modifier tout ce que vous voulez, et même ajouter de nouvelles choses.

L'objectif est de développer :

* Une **API Rest** avec **Symfony**, en utilisant **API Platform** ([TD4 de Symfony]({{site.baseurl}}/tutorials/tutorial4)). Il s'agit de la partie **back-end** du service que vous allez développer.

* Une application cliente développée avec Vue.js qui communiquera avec cette API afin de réaliser une interface pour ce service ([TD3 de Vue.js](https://matthieu-rosenfeld.github.io/tutorials/TD3.html)). Il s'agit donc de la partie **front-end** de votre service.

### API REST (Symfony + API Platform)

La première partie consiste donc au développement d'une **API REST** autour du thème de l'**organisation d'événements** en utilisant Symfony et API Platform, comme dans le [TD4]({{site.baseurl}}/tutorials/tutorial4).

L'idée est que vous choisissiez un type "d'événement" sur lequel portera votre application (par exemple organisation de concerts, de playtests, de compétitions de E-Sport... Ce que vous voulez !). 

Voici les détails de l'**API REST** qui devra être développée :

* L'API doit permettre de gérer des **événements** d'un certain **thème** (un **domaine d'événements** que l'équipe choisira) organisés par différents utilisateurs.

* L'API permet à des utilisateurs de s'**inscrire**, de s'**authentifier**, de **modifier** les informations de leurs comptes, de supprimer leur compte, etc.

* Un utilisateur ayant le statut **organisateur** peut créer un **événement** en précisant diverses informations générales : nom, dates et horaires de début et de fin, si l'événement sera payant (et dans ce cas, son prix) et le nombre maximum de participants.

* Des informations spécifiques au **thème** retenu devront aussi être renseignées : par exemple, on peut imaginer que certains événements sportifs ou e-sportifs sont liés à un cash prize, qu'une LAN party va lister le matériel à amener, les jeux à installer, que la projection d'un film va lister le genre du film, son synopsis, etc... Bien sûr, certaines informations peuvent être obligatoires ou optionnelles.

* Seuls les utilisateurs ayant le statut d'**organisateur** peuvent créer des événements.

* Lors de la création d'un événement, l'organisateur doit pouvoir choisir de rendre publique ou non la **liste des participants**. Si cette liste est **publique**, elle est donc **sérialisée** quand les données dans l'événement sont lues.

* L'organisateur ayant créé un événement peut le **modifier** et le **supprimer**.

* Les utilisateurs peuvent consulter les événements existants et s'**inscrire** à un événement (s'il reste des places et qu'ils ne sont pas déjà inscrits à un événement qui rentre en conflit, à cause des horaires). Ils peuvent aussi se **désinscrire** d'un événement.

* Les utilisateurs peuvent consulter la liste et les détails de tous les événements auxquels ils sont **inscrits**.

* Les organisateurs peuvent consulter la liste et les détails de tous les événements qu'ils **organisent**.

* Les utilisateurs ayant le rôle **administrateur** peuvent supprimer des événements et des comptes utilisateur.

Vous serez attentif à ce que votre projet contienne :
* un **modèle de données** suffisamment riche,
* des **groupes** de normalisation, dénormalisation, de validation, correctement exploités afin de contrôler les données que l'on récupère ou que l'on écrit.
* des **ressources** en relation avec votre thème (comme `/utilisateurs`, `/objets`, etc), et des **sous-ressources adéquates** (par exemple, nous avions créé la sous-ressource `/utilisateurs/{id}/publications` en TD),
* des **attributs** pour gérer les différentes contraintes (**assertions**) métiers au niveau des propriétés des ressources,
* de la **documentation** (au niveau du code et de l'API),
* l'exploitation des différents **verbes HTTP** (GET, POST, PATCH, DELETE...). Il faudra notamment limiter les verbes utiliser sur certaines ressources,
* l'authentification avec des **JWTs** qui renvoient des cookies et diverses informations (comme dans le TD), et un système de **rafraîchissement** par token,
* des **StateProcessor** (en plus de celui utilisé pour l'inscription),
* une gestion convenable des **permissions**, notamment avec le paramètre **security** des attributs liés à API Platformn, des **rôles** et des **voters**.

La seconde partie du projet consistera à la réalisation d'une interface (front-end en Vue.js) qui exploitera/consommera votre API.

Pour vous aider dans la réalisation du projet, voici quelques pistes :

* Le [TD4]({{site.baseurl}}/tutorials/tutorial4) vous donne une bonne introduction à **API Platform**. La plupart des choses dont vous aurez besoin pour réaliser votre projet sont introduites dans ce TD.

* La [documentation officielle](https://api-platform.com/docs/symfony/) d'API Platform est assez complète et peut beaucoup vous aider!

* En TD, nous avons abordé la génération automatique de **groupes de validation**. Il est possible de faire la même chose pour les [groupes de sérialisation](https://api-platform.com/docs/core/serialization/#changing-the-serialization-context-on-a-per-item-basis-for-symfony).

### Application cliente (Vue.js)

La seconde partie du projet consiste à développer une application front-end en **Vue.js** permettant **d'exploiter votre API d'organisation d'événements** ! Globalement, c'est toute l'idée du [TD3](https://matthieu-rosenfeld.github.io/tutorials/TD3.html) où on construit le front-end de The Feed.

On attend de vous que vous exploitiez au mieux le concept de **réactivité** que nous avons exploré pendant les cours associés.

L'objectif est de développer un front exploitant toutes les possibilités de l'API à l'aide de `Vue.js`. Il faudra adapter la présentation de l'interface au thème choisi. Vous n'allez pas présenter de la même façon un site permettant d'organiser des concerts ou des pièces de théâtres. Ce front devra donc permettre d'utiliser les fonctionnalités suivantes :

* Permettre à des utilisateurs de s'**inscrire**, de s'**authentifier**, de **modifier** les informations de leurs comptes, de supprimer leur compte, etc.

* Permettre aux **organisateurs** de **créer**, **modifier** et **supprimer** des **événements** (un organisateur ne peut modifier ou supprimer que les événements qui lui appartiennent).

* Permettre aux **administrateurs** de **supprimer** des **comptes** (sauf ceux des autres administrateurs) et n'importe quel **événement**.

* N'importe quel utilisateur (connecté ou non) doit pouvoir consulter la liste des événements organisés.

* N'importe quel utilisateur peut consulter les détails d'un événement organisé. La liste des membres inscrits sera affichée si elle est publique ou que l'utilisateur est l'organisateur de l'événement.

* Un utilisateur connecté doit pouvoir consulter la liste des événements auquel il est **inscrit**, et s'**inscrire** ou se **désinscrire** d'un événement.

* Un organisateur doit pouvoir consulter la liste des événements qu'il organise.

* Ce projet sera aussi relié au **projet annuaire** : un utilisateur aura la possibilité d'ajouter son code identifiant du projet annuaire pour que certaines informations de l'API de l'annuaire soient utilisées sur la page profil (en bonus, on pourrait aussi l'utiliser pour remplir automatiquement certains champs lors de l'inscription).

* Vous pouvez si vous le désirez ajouter d'autres fonctionnalités, notamment pour les autres rôles, mais cela ne vous est pas demandé. 

Vous serez attentif à ce que votre projet contienne :
* des routes nommées,
* une gestion correcte de la connexion / déconnexion / rafraîchissement du token s'il expire pendant la navigation,
* un découpage pertinent en vues et composants,
* une gestion des différentes erreurs possibles lors des requêtes à l'API,
* un code correctement typé avec TypeScript,
* des notifications (messages flashes) pour améliorer la navigation.

Vous pouvez utiliser un framework CSS.