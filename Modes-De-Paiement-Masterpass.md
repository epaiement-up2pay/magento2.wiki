Masterpass est un service de portefeuille numérique gratuit. Les données de paiement et d’expédition sont stockées. Ainsi, le consommateur peut effectuer des achats sans avoir à saisir de nouveau l’adresse de livraison/facturation ou les données de la carte de crédit.

Le portefeuille Masterpass fonctionne avec les principales cartes de crédit, de débit et cartes prépayées, comme Mastercard, Maestro, Diners Club International, Discover, Visa et American Express.

# Configuration Masterpass

1. Sélectionnez **Boutiques/Configuration.**

2. Allez sur **Ventes** et défilez jusqu’à **Modes de paiement.**

3. Sélectionnez **Crédit Agricole Masterpass** pour ouvrir la page de configuration Masterpass:

[![Configuration Masterpass](img/thumbs/Credit_Agricole_Masterpass_ed_scal.png)](img/Credit_Agricole_Masterpass_ed.png)

## Envoyer des informations supplémentaires

Si ce champ est défini sur **Oui,** des données supplémentaires seront envoyées pour la prévention de la fraude. Ces renseignements complémentaires incluent l’adresse de facturation/livraison, le panier de commande et le descripteur.

## Action de paiement

Deux actions de paiement différentes sont possibles avec le mode de paiement Masterpass:

**1. Autorisation:** Les paiements des commandes ne sont pas capturés/facturés mais seulement autorisés par le consommateur, donc uniquement réservés. Pour les transactions de débit, vous devez confirmer/capturer le montant manuellement.

- Cette action de paiement du mode de paiement Masterpass déclenche le type de transaction **autorisation.**
- La commande créée dans la gestion des commandes Magento 2 aura le statut **Autorisé.**

**2. Capture de données:** Définissez l’action de paiement sur **Capture de données** pour capturer/facturer automatiquement les paiements des commandes.

- Cette action de paiement du mode de paiement Masterpass déclenche le type de transaction **achat.**
- La commande créée dans la gestion des commandes Magento 2 aura le statut **En cours de traitement.**

# Opérations de traitement ultérieur prises en charge

1. Sélectionnez **Ventes/Commandes** pour accéder aux opérations de traitement ultérieur:
   ![PostPro_Step1](img/Credit_Agricole_Post_Processing_1.png)</br>

   [![Transaction_table](img/thumbs/Credit_Agricole_Sales_Orders_Table_ed_scal.png)](img/Credit_Agricole_Sales_Orders_Table_ed.png) </br>

2. Cliquez sur **Vue** dans la colonne **Action** pour afficher les détails de la commande. Toutes les opérations de traitement ultérieur disponibles sont affichées, par ex.:</br>

   [![Transaction_details](img/thumbs/Credit_Agricole_Order_Account_Information_Status_Processing_ed_scal.png)](img/Credit_Agricole_Order_Account_Information_Status_Processing_ed.png) </br>

En fonction de vos paramètres **Action de paiement,** il existe différentes options pour les opérations de traitement ultérieur Masterpass:

## Action de paiement: **autorisation**

**1. Annulation:** Déclenche le type de transaction **annulation-autorisation.** Le paiement sera annulé.

**2. Capture de données:** Déclenche le type de transaction **capture de données-autorisation.** Le paiement sera capturé/facturé.

**3. Remboursement:** Déclenche le type de transaction **annulation-capture de données.** Le paiement/la facture sera remboursé.

## Action de paiement: **capture de données**

**1. Remboursement:** Déclenche le type de transaction **remboursement-achat.** Le paiement/la facture sera remboursé.

L’option **Remboursement partiel/Capture de données** est également disponible. Il est possible de faire un **Remboursement partiel/Capture de données** jusqu’au remboursement complet du paiement.

Allez sur la page [Opérations de traitement ultérieur](Opérations-de-traitement-ultérieur) pour accéder au guide étape par étape pour les types de transaction **annulation,** **capture de données** et **remboursement.**

---

Veuillez noter que la gestion des stocks n’est pas incluse dans les opérations de traitement ultérieur de l’extension Crédit Agricole, elle est uniquement disponible dans la gestion des commandes Magento 2.
