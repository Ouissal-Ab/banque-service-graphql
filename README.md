# Banque Service – API GraphQL avec Spring Boot

## Objectif

Créer une API GraphQL avec Spring Boot pour gérer des comptes bancaires : création de comptes, consultation, recherche par identifiant et calcul de statistiques sur les soldes.

## Description des images

### Création du premier compte
Mutation `saveCompte` qui crée un compte COURANT avec un solde de 1500. Le compte reçoit l'identifiant 1.

![Création du premier compte](Screenshots/Image1.png)

### Liste des comptes (un compte)
Requête `allComptes` après la première création : la liste contient un seul compte.

![Liste avec un compte](Screenshots/AllCOMPTES.png)

### Création du deuxième compte
Mutation `saveCompte` qui crée un compte EPARGNE avec un solde de 3000. Le compte reçoit l'identifiant 2.

![Création du deuxième compte](Screenshots/Compte2.png)

### Liste des comptes (deux comptes)
Requête `allComptes` : les deux comptes s'affichent avec leur identifiant, leur solde, leur date de création et leur type.

![Liste avec deux comptes](Screenshots/2comptes.png)

### Recherche par identifiant
Requête `compteById(id: 1)` : elle renvoie uniquement le compte numéro 1.

![Recherche par id](Screenshots/ById.png)

### Requêtes nommées
Deux requêtes nommées, `q1` et `q2`, dans le même onglet. Chacune demande des champs différents.

![Requêtes nommées](Screenshots/Image3.png)

### Requête avec paramètre
La requête utilise une variable `$id`, dont la valeur `{ "id": 1 }` est donnée dans le panneau Variables.

![Requête avec variable](Screenshots/Variable.png)

### Statistiques des soldes
Requête `totalSolde` : elle renvoie le nombre de comptes (2), la somme des soldes (4500) et la moyenne (2250).

![Statistiques des soldes](Screenshots/Somme.png)