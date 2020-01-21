Sofort (appelé également Pay Now., Transfert bancaire en ligne., précédemment connu sous le nom de SOFORT, VIREMENT BANCAIRE AVEC SOFORT) est un mode de paiement direct en ligne proposé par Klarna. Sofort fonctionne avec les systèmes bancaires en ligne établis par les banques et sert d’intermédiaire entre une boutique en ligne et le compte bancaire en ligne d’un consommateur.

# Configuration Sofort.

1. Sélectionnez **Boutiques/Configuration.**

2. Allez sur **Ventes** et défilez jusqu’à **Modes de paiement.**

3. Sélectionnez **Crédit Agricole Sofort.** pour ouvrir la page de configuration Sofort.:</br>

[![Configuration Sofort.](img/thumbs/Credit_Agricole_Sofort._ed_scal.png)](img/Credit_Agricole_Sofort._ed.png)

## Action de paiement

Les transactions par Sofort n’admettent que l’option **Capture de données** et la transaction **débit** est déclenchée avec le mode de paiement Sofort.

Les transactions réussies (par ex. les paiements de commandes) sont capturées/facturées automatiquement et ne doivent pas être confirmées manuellement.

## Envoyer des informations supplémentaires

Si ce champ est défini sur **Oui,** des données supplémentaires seront envoyées pour la prévention de la fraude. Ces renseignements complémentaires incluent l’adresse de facturation/livraison, le panier de commande et le descripteur.

## Opérations de traitement ultérieur prises en charge

1. Sélectionnez **Ventes/Commandes** pour accéder aux opérations de traitement ultérieur:
   ![PostPro_Step1](img/Credit_Agricole_Post_Processing_1.png)</br>

   [![Transaction_table](img/thumbs/Credit_Agricole_Sales_Orders_Table_ed_scal.png)](img/Credit_Agricole_Sales_Orders_Table_ed.png) </br>

2. Cliquez sur **Vue** dans la colonne **Action** pour afficher les détails de la commande. Toutes les opérations de traitement ultérieur disponibles sont affichées, par ex.:</br>

   [![Transaction_details](img/thumbs/Credit_Agricole_Order_Account_Information_Status_Processing_ed_scal.png)](img/Credit_Agricole_Order_Account_Information_Status_Processing_ed.png) </br>

Sofort prend en charge l’opération de traitement ultérieur **Remboursement** par Virement SEPA. Pour en savoir davantage sur l’activation et la configuration des remboursements via Sofort, reportez-vous à la page [Virement SEPA](Modes-De-Paiement-Virement-SEPA).

Le type de transaction **Virement SEPA** est déclenché si vous cliquez sur le bouton **Remboursement.** Le paiement/la facture sera remboursé.

L’option **Remboursement partiel** est également disponible. Il est possible de faire un **Remboursement partiel** jusqu’au remboursement complet du paiement.

Allez sur la page [Opérations de traitement ultérieur](Opérations-de-traitement-ultérieur) pour accéder au guide étape par étape pour les types de transaction **annulation,** **capture de données** et **remboursement.**

---

Veuillez noter que la gestion des stocks n’est pas incluse dans les opérations de traitement ultérieur de l’extension Crédit Agricole, elle est uniquement disponible dans la gestion des commandes Magento 2.
