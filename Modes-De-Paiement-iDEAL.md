iDEAL est le mode de paiement de ventes en ligne le plus répandu aux Pays-Bas. Les consommateurs peuvent effectuer des achats en ligne par virement direct à partir de leurs comptes bancaires. iDEAL est accepté par les plus grandes banques néerlandaises et les transactions de paiement sont exécutées en ligne via le système bancaire.

# Configuration iDEAL
1. Sélectionnez **Boutiques/Configuration.**

2. Allez sur **Ventes** et défilez jusqu’à **Modes de paiement.**

3. Sélectionnez **Crédit Agricole iDEAL** pour ouvrir la page de configuration iDEAL:

  [![Configuration iDEAL ](img/thumbs/Credit_Agricole_iDEAL_ed_scal.png)](img/Credit_Agricole_iDEAL_ed.png) </br>

## Envoyer des informations supplémentaires
Si ce champ est défini sur **Oui,** des données supplémentaires seront envoyées pour la prévention de la fraude. Ces renseignements complémentaires incluent l’adresse de facturation/livraison, le panier de commande et le descripteur.

## Action de paiement
Le paiement avec le mode de paiement iDEAL n’admet que l’option **Achat** et la transaction **débit** est déclenchée avec le mode de paiement iDEAL.  

Les transactions réussies (par ex. les paiements de commandes) sont capturées/facturées automatiquement et ne doivent pas être confirmées manuellement.

# Opérations de traitement ultérieur prises en charge

1. Sélectionnez **Ventes/Commandes** pour accéder aux opérations de traitement ultérieur:
  ![PostPro_Step1](img/Credit_Agricole_Post_Processing_1.png)</br>

    [![Transaction_table](img/thumbs/Credit_Agricole_Sales_Orders_Table_ed_scal.png)](img/Credit_Agricole_Sales_Orders_Table_ed.png) </br>

2. Cliquez sur **Vue** dans la colonne **Action** pour afficher les détails de la commande. Toutes les opérations de traitement ultérieur disponibles sont affichées, par ex.: </br>
  [![Transaction_details](img/thumbs/Credit_Agricole_Order_Account_Information_Status_Processing_ed_scal.png)](img/Credit_Agricole_Order_Account_Information_Status_Processing_ed.png) </br>

Le type de transaction **Virement SEPA** est déclenché si vous cliquez sur le bouton **Remboursement.** Le paiement/la facture sera remboursé.

L’option **Remboursement** partiel est également disponible. Il est possible de faire un **Remboursement** partiel jusqu’au remboursement complet du paiement.

iDEAL prend en charge l’opération de traitement ultérieur **Remboursement** par virement SEPA. Pour en savoir davantage sur l’activation et la configuration des remboursements via iDEAL, reportez-vous à la page [Virement SEPA](Modes-De-Paiement-Virement-SEPA).

Allez sur la page [Opérations de traitement ultérieur](Opérations-de-traitement-ultérieur) pour accéder au guide étape par étape pour les types de transaction **annulation,** **capture de données** et **remboursement.**

***

Veuillez noter que la gestion des stocks n’est pas incluse dans les opérations de traitement ultérieur de l’extension Crédit Agricole, elle est uniquement disponible dans la gestion des commandes Magento 2.
