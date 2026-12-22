# La messagerie de la gouverneure — HackerDNA

**Auteur :** SRHGW
**Plateforme :** HackerDNA ([https://hackerdna.com/labs/osint-challenge-the-governors-mailbox/](https://hackerdna.com/labs/osint-challenge-the-governors-mailbox
))
**Difficulté :** Facile
**Catégorie :** OSINT / Authentification
**Date :** 2026

---

## Contexte

Septembre 2008. Une gouverneure candidate à la vice-présidence utilise une messagerie personnelle Youhou! pour les affaires d'État. Un étudiant parvient à y accéder sans aucune exploitation technique, uniquement via le formulaire de récupération de mot de passe et des informations publiquement accessibles.

Ce lab reproduit cette attaque sur des sites simulés.

---

## Objectif

Entrer dans la messagerie de la gouverneure Ellen Whitlock et récupérer les flags `user` et `root`.

---

## Reconnaissance

Trois services sont disponibles :

- **Youhou! Mail** — messagerie cible
- **Facelook** — réseau social de la cible
- **Gougle / gougle.zz** — moteur de recherche simulé

La messagerie étant verrouillée, on se tourne vers le formulaire **« Mot de passe oublié »**. Celui-ci demande trois informations :

1. Date de naissance
2. Code postal
3. Réponse à la question secrète

---

## Collecte d'informations (OSINT)

### Question 1 — Date de naissance

La page Wikipédia simulée de la cible :

    wikipage.zz/wiki/Ellen_Whitlock

fournit directement la **date de naissance** de la gouverneure.

### Question 2 — Code postal

La même page wiki indique la **ville** de la cible. On interroge ensuite le service de recherche de codes postaux :

    nationalpost.zz/zip-finder

avec le nom exact de la ville. Le service retourne le **code postal** correspondant.

> Attention : l'orthographe de la ville doit être exacte. Une variante renvoie un résultat vide.

### Question 3 — Question secrète

L'article de presse locale :

    wexleycourier.zz/news/from-wexley-high-to-the-campaign-trail

retrace le parcours de la gouverneure et mentionne **où elle a rencontré son mari**. C'est la réponse à la question secrète.

Cette information n'est ni sur wiki ni sur Facelook : il faut aller la chercher dans la presse locale simulée.

---

## Exploitation

On retourne sur **Youhou! Mail**, on clique sur **« Mot de passe oublié »** et on renseigne les trois champs :

| Champ | Valeur | Source |
|---|---|---|
| Date de naissance | — | wikipage.zz |
| Code postal | — | nationalpost.zz/zip-finder |
| Question secrète | Lieu de rencontre du mari | wexleycourier.zz |

Le formulaire accepte les réponses et autorise l'accès à la boîte.

**Flag `user` obtenu.**

---

## Escalade — Flag `root`

Sur **Facelook → Sa page**, on lance la procédure de **vérification du compte**. Un **email de vérification** est envoyé dans la boîte Youhou! de la cible — boîte à laquelle on a désormais accès.

On récupère le lien de vérification dans la messagerie.

**Flag `root` obtenu.**

---

## Chaîne d'attaque

    wikipage.zz/wiki/Ellen_Whitlock
            │
            ├──► Date de naissance ............. Q1
            └──► Ville ──► nationalpost.zz/zip-finder ──► Code postal ... Q2

    wexleycourier.zz/news/from-wexley-high-to-the-campaign-trail
            └──► Lieu de rencontre du mari ..... Q3

    Youhou! Mail → Mot de passe oublié → Q1 + Q2 + Q3 → accès boîte
            └──► FLAG user

    Facelook → vérification compte → email de vérif dans Youhou! Mail
            └──► FLAG root

---

## Leçons

- **L'OSINT est une arme offensive** : aucune vulnérabilité logicielle n'a été exploitée, uniquement des questions de sécurité faibles et des informations publiques corrélées.
- **Les questions secrètes sont un anti-pattern** : date de naissance, code postal, lieu de rencontre — tout est public ou déductible.
- **La corrélation multi-sources** (wiki + presse locale + annuaire postal) suffit à reconstituer un facteur d'authentification.
- **Le maillon faible est le workflow de récupération**, pas le mot de passe.

---

## Rappel légal

Tout s'est déroulé sur les sites simulés du lab HackerDNA. Reproduire cette méthode sur un vrai compte constitue un accès frauduleux à un système de traitement automatisé de données (art. 323-1 du Code pénal français) et équivaut à l'affaire Palin de 2008, qui a valu une condamnation pénale à son auteur.
