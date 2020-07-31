PayPal est un service mondial de paiement en ligne qui traite les paiements en ligne et permet de transférer des fonds. C’est un portefeuille électronique qui permet aux consommateurs d’effectuer et de recevoir des paiements sans avoir à communiquer leurs coordonnées bancaires.

# Configuration PayPal

1. Sélectionnez **Boutiques/Configuration.**

2. Allez sur **Ventes** et défilez jusqu’à **Modes de paiement.**

3. Sélectionnez **PayPal** pour ouvrir la page de configuration : <br/>

[![Configuration PayPal](img/thumbs/Credit_Agricole_PayPal_ed_scal.png)](img/Credit_Agricole_PayPal_ed.png)

## Action de paiement

Deux actions de paiement différentes sont possibles avec le mode de paiement PayPal :

**1. Autorisation :** Les paiements des commandes ne sont pas capturés/facturés mais seulement autorisés par le consommateur, donc réservés uniquement. Pour les transactions de débit, vous devez confirmer/capturer le montant manuellement.

- Cette action de paiement du mode de paiement PayPal déclenche le type de transaction **Autorisation.**
- La commande créée dans la gestion des commandes Magento 2 aura le statut **Autorisé.**

**2. Achat :** Les paiements des commandes sont capturés/facturés automatiquement.

- Cette action de paiement du mode de paiement PayPal déclenche le type de transaction **Achat.**
- La commande créée dans la gestion des commandes Magento 2 aura le statut **En cours de traitement.**

## Panier de commande

Avec Paypal, le consommateur peut visualiser le contenu du panier de commande durant la finalisation de la commande. Pour activer cette option, définissez le **Panier de commande** sur **Oui.**

## Envoyer des informations supplémentaires

Si ce champ est défini sur **Oui,** des données supplémentaires seront envoyées pour la prévention de la fraude. Ces renseignements complémentaires incluent l’adresse de facturation/livraison, le panier de commande et le descripteur.

# Opérations de traitement ultérieur prises en charge

1. Sélectionnez **Ventes/Commandes** pour accéder aux opérations de traitement ultérieur :<br/>
   ![PostPro_Step1](img/Credit_Agricole_Post_Processing_1.png)<br/>

   [![Transaction_table](img/thumbs/Credit_Agricole_Sales_Orders_Table_ed_scal.png)](img/Credit_Agricole_Sales_Orders_Table_ed.png) <br/>

2. Cliquez sur **Vue** dans la colonne **Action** pour afficher les détails de la commande. Toutes les opérations de traitement ultérieur disponibles sont affichées, par ex. :<br/>

   [![Transaction_details](img/thumbs/Credit_Agricole_Order_Account_Information_Status_Processing_ed_scal.png)](img/Credit_Agricole_Order_Account_Information_Status_Processing_ed.png) <br/>

En fonction de vos paramètres **Action de paiement,** il existe différentes options pour les opérations de traitement ultérieur PayPal :

## Action de paiement : **Autorisation**

**1. Annulation :** Déclenche le type de transaction **Annulation autorisation.** Le paiement sera annulé.

**2. Capture :** Déclenche le type de transaction **Autorisation de capture.** Le paiement sera capturé/facturé.

**3. Remboursement :** Déclenche le type de transaction **Capture du remboursement.** Le paiement/la facture sera remboursé.

L'option **Capture partielle/Remboursement partiel** est également disponible. Il est possible de faire une **Capture partielle/Remboursement partiel** jusqu'à la capture complète ou le remboursement total du paiement.

## Action de paiement : **Achat**

**1. Remboursement :** Déclenche le type de transaction **Remboursement de débit.** Le paiement/la facture sera remboursé.

L’option **Remboursement partiel** est également disponible. Il est possible de faire un **Remboursement partiel** jusqu’au remboursement complet du paiement.

Allez sur la page [Opérations de traitement ultérieur](Opérations-de-traitement-ultérieur) pour accéder au guide étape par étape pour les types de transaction **Annulation,** **Capture** et **Remboursement.**

---

Veuillez noter que la gestion des stocks n’est pas incluse dans les opérations de traitement ultérieur de l’extension Crédit Agricole, elle est uniquement disponible dans la gestion des commandes Magento 2.
