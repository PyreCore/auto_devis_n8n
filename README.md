# Devis automatisé avec n8n

Workflow n8n qui reçoit des demandes de devis par formulaire, les trie selon le budget et prévient le gérant par e-mail.

## Présentation

Un visiteur remplit un formulaire en ligne. n8n lit son budget, envoie un e-mail de notification avec toutes les informations, puis classe cet e-mail dans Gmail avec une étiquette qui correspond au niveau de budget. Le gérant voit tout de suite quelles demandes sont les plus importantes.

## Le formulaire

Le formulaire s'appelle « Demande de Devis ». Il pose quatre questions, toutes obligatoires :

- Nom
- Adresse e-mail
- Budget, au choix parmi trois tranches
- Message

## Les trois tranches de budget

| Tranche | Budget | Étiquette Gmail |
| --- | --- | --- |
| Petit | 150 000 FCFA à 450 000 FCFA | BAS |
| Moyen | 460 000 FCFA à 900 000 FCFA | MOYEN |
| Haut | 950 000 FCFA à 1 500 000 FCFA | HAUT |

## Fonctionnement du workflow

1. **Formulaire de demande de Devis** : déclenche le workflow quand quelqu'un envoie le formulaire.
2. **Switch budget de devis** : lit la réponse sur le budget et envoie la demande vers l'une des trois branches.
3. **Envoyer message** (petit, moyen ou haut budget) : un nœud Gmail envoie un e-mail « Nouvelle demande de devis » au gérant, avec le nom, l'e-mail, le budget, le message et la date d'envoi.
4. **Label pour les messages** : un second nœud Gmail ajoute l'étiquette BAS, MOYEN ou HAUT à l'e-mail envoyé.

## Installation

1. Importer le fichier JSON du workflow dans n8n (copier-coller sur le canevas).
2. Connecter un compte Gmail dans n8n avec OAuth Google Cloud.
3. Créer trois étiquettes dans Gmail : BAS, MOYEN et HAUT.
4. Dans chaque nœud « Label », choisir l'étiquette qui correspond.
5. Dans chaque nœud « Envoyer message », mettre l'adresse qui doit recevoir les notifications.
6. Activer le workflow, puis ouvrir l'URL du formulaire pour le tester.

## Sauvegarde sur GitHub

n8n n'a pas pu être synchronisé complètement avec GitHub. Pour contourner ce manque, j'ai créé une automatisation dédiée qui fait la sauvegarde à ma place. C'est ce qui permet d'envoyer chaque workflow dans le dépôt le plus simplement possible.

Ce workflow est sauvegardé dans le dépôt par un autre workflow n8n, « GitHub Devis ». Il récupère le workflow, retire les identifiants de connexion, puis envoie le JSON dans `workflow/devis.json` avec un commit daté.

## Sécurité

Le fichier JSON ne contient aucun mot de passe ni jeton, car les `credentials` sont retirés avant la sauvegarde. Il contient en revanche l'adresse e-mail du gérant et les identifiants des étiquettes Gmail : à vérifier si le dépôt est public.

## Auteur

PyreCore, étudiant à l'USTM, en apprentissage de l'automatisation avec n8n.
