Pay by Bank app de Mastercard facilite les virements bancaires mobiles. Les consommateurs peuvent effectuer des paiements via l’application de leur banque sans avoir à saisir leurs données de paiement et mots de passe.

Pay by Bank app n’est *disponible qu’au Royaume-Uni.* Pay by Bank app peut être utilisée avec l’application Pingit de Barclays et avec les autres banques qui seront affiliées.

# Configuration Pay by Bank app
1. Sélectionnez **Boutiques/Configuration.**

2. Allez sur **Ventes** et défilez jusqu’à **Modes de paiement.**

3. Sélectionnez **Pay by Bank app** pour ouvrir la page de configuration :<br/>

  [![Configuration Pay by Bank app](img/thumbs/Credit_Agricole_Pay_by_Bank_app_ed_scal.png)](img/Credit_Agricole_Pay_by_Bank_app_ed.png) <br/>

## Action de paiement
Les transactions par Pay by Bank app n’admettent que l’option **Achat** et la transaction **Débit** est déclenchée avec le mode de paiement Pay by Bank app.

Les transactions réussies (par ex. les paiements de commandes) sont capturées/facturées automatiquement et ne doivent pas être confirmées manuellement.

## Envoyer des informations supplémentaires
Si ce champ est défini sur **Oui,** des données supplémentaires seront envoyées pour la prévention de la fraude. Ces renseignements complémentaires incluent l’adresse de facturation/livraison, le panier de commande et le descripteur.

## String retour du site marchand
Entrez une URL dans le champ **String retour du site marchand** pour rediriger le consommateur vers votre boutique à partir de leurs applications de services bancaires mobiles.

# Opérations de traitement ultérieur prises en charge
1. Sélectionnez **Ventes/Commandes** pour accéder aux opérations de traitement ultérieur :<br/>
  ![PostPro_Step1](img/Credit_Agricole_Post_Processing_1.png)<br/>

    [![Transaction_table](img/thumbs/Credit_Agricole_Sales_Orders_Table_ed_scal.png)](img/Credit_Agricole_Sales_Orders_Table_ed.png) <br/>

2. Cliquez sur **Vue** dans la colonne **Action** pour afficher les détails de la commande. Toutes les opérations de traitement ultérieur disponibles sont affichées, par ex. :<br/>
  [![Transaction_details](img/thumbs/Credit_Agricole_Order_Account_Information_Status_Processing_ed_scal.png)](img/Credit_Agricole_Order_Account_Information_Status_Processing_ed.png) <br/>

Pay by Bank app prend en charge l’opération de traitement ultérieur **Remboursement.**

Le type de transaction **Remboursement de débit** est déclenché si vous cliquez sur le bouton **Remboursement.** Le paiement/la facture sera remboursé.

L’option **Remboursement partiel** est également disponible. Il est possible de faire un **Remboursement partiel** jusqu’au remboursement complet du paiement.

Allez sur la page [Opérations de traitement ultérieur](Opérations-de-traitement-ultérieur) pour accéder au guide étape par étape pour les types de transaction **Annulation,** **Capture** et **Remboursement.**

***

Veuillez noter que la gestion des stocks n’est pas incluse dans les opérations de traitement ultérieur de l’extension Crédit Agricole, elle est uniquement disponible dans la gestion des commandes Magento 2.
