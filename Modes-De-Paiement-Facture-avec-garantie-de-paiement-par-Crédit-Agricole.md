La facture avec garantie de paiement permet aux consommateurs de payer sur facture après réception de la marchandise et garantit que les marchands reçoivent le montant dû (frais moins élevés) de la part du fournisseur de services financiers, même si le consommateur ne règle pas le paiement.

# Configuration Facture avec garantie de paiement par Crédit Agricole
1. Sélectionnez **Boutiques/Configuration.**

2. Allez sur **Ventes** et défilez jusqu’à **Modes de paiement.**

3. Sélectionnez **Crédit Agricole Facture avec garantie de paiement par Crédit Agricole** pour ouvrir la page de configuration Facture avec garantie de paiement par Crédit Agricole:

  [![Configuration Facture avec garantie de paiement par Crédit Agricole](img/thumbs/Credit_Agricole_Guaranteed_Invoice_ed_scal.png)](img/Credit_Agricole_Guaranteed_Invoice_ed.png) </br>

## Action de paiement
Les transactions avec le mode de paiement Facture avec garantie de paiement par Crédit Agricole ne permettent que l’action de paiement **Autorisation** qui déclenche le type de transaction **autorisation** du mode de paiement Facture avec garantie de paiement par Crédit Agricole.

Dès que la commande est prête, la transaction peut être **capturée,** la demande de paiement étant confirmée, la commande peut être expédiée au consommateur.

## Paiement à partir de pays spécifiques
Durant la finalisation de la commande, le consommateur ne peut sélectionner le mode de paiement Facture avec garantie de paiement par Crédit Agricole que si le pays de facturation fait partie des pays déterminés dans ce menu. Appuyez sur Ctrl et cliquez sur un pays pour le sélectionner/désélectionner. **Allemagne (DE) et Autriche (AT)** sont définis par défaut comme pays de facturation acceptés, mais il est possible de modifier ce paramètre dans la liste des pays disponibles dans la solution e-commerce.  
Sélectionnez les pays selon votre contrat Crédit Agricole.

## Envoyer des informations supplémentaires
Si ce champ est défini sur **Oui,** des données supplémentaires seront envoyées pour la prévention de la fraude. Ces renseignements complémentaires incluent l’adresse de facturation/livraison, le panier de commande et le descripteur.

## L’adresse de facturation et l’adresse de livraison doivent être identiques
Si ce champ est défini sur **Oui,** uniquement les consommateurs avec une adresse de facturation et une adresse de livraison identique peuvent passer une commande.

## Montant plancher de commande
Durant la finalisation de la commande, le consommateur ne peut sélectionner le mode de paiement Facture avec garantie de paiement par Crédit Agricole que le montant total de la commande est supérieur à la valeur minimale fixée ici.   
Sélectionnez le montant plancher selon votre contrat Crédit Agricole.

## Montant plafond de commande
Durant la finalisation de la commande, le consommateur ne peut sélectionner le mode de paiement Facture avec garantie de paiement par Crédit Agricole que le montant total de la commande est inférieur à la valeur maximale fixée ici.   
Sélectionnez le montant plafond selon votre contrat Crédit Agricole.


# Opérations de traitement ultérieur prises en charge

1. Sélectionnez **Ventes/Commandes** pour accéder aux opérations de traitement ultérieur:
  ![PostPro_Step1](img/Credit_Agricole_Post_Processing_1.png)</br>

    [![Transaction_table](img/thumbs/Credit_Agricole_Sales_Orders_Table_ed_scal.png)](img/Credit_Agricole_Sales_Orders_Table_ed.png) </br>

2. Cliquez sur **Vue** dans la colonne **Action** pour afficher les détails de la commande. Toutes les opérations de traitement ultérieur disponibles sont affichées, par ex.: </br>
  [![Transaction_details](img/thumbs/Credit_Agricole_Order_Account_Information_Status_Pending_Payment_ed_scal.png)](img/Credit_Agricole_Order_Account_Information_Status_Pending_Payment_ed.png) </br>

Si le statut est défini sur autorisé, les opérations de traitement ultérieur suivantes sont possibles:

**1. Annulation:** Déclenche le type de transaction **annulation-autorisation.** Le paiement sera annulé.

**2. Capture de données:** Déclenche le type de transaction **capture de données-autorisation.** Le paiement sera capturé/facturé.

**3. Remboursement:** Déclenche le type de transaction **remboursement-capture de données.** Le paiement/la facture sera remboursé.

Allez sur la page [Opérations de traitement ultérieur](Opérations-de-traitement-ultérieur) pour accéder au guide étape par étape pour les types de transaction **annulation,** **capture de données** et **remboursement.**

***

Veuillez noter que la gestion des stocks n’est pas incluse dans les opérations de traitement ultérieur de l’extension Crédit Agricole, elle est uniquement disponible dans la gestion des commandes Magento 2.
