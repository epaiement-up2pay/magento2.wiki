Avec le prélèvement SEPA Core, les créanciers peuvent encaisser des paiements en euros, aussi bien au niveau national que dans les autres États membres de la zone SEPA.

_Le prélèvement SEPA sur cette page se rapporte toujours au prélèvement SEPA Core._

# Configuration Prélèvement SEPA

1. Sélectionnez **Boutiques/Configuration.**

2. Allez sur **Ventes** et défilez jusqu’à **Modes de paiement.**

3. Sélectionnez **Crédit Agricole Prélèvement SEPA** pour ouvrir la page de configuration:</br>

[![Configuration Prélèvement SEPA](img/thumbs/Credit_Agricole_SEPA_Direct_Debit_ed_scal.png)](img/Credit_Agricole_SEPA_Direct_Debit_ed.png)

## Identifiant créancier

Pour créer un mandat de prélèvement SEPA, un identifiant créancier est obligatoire et la configuration des champs demandant le nom et l’adresse du créancier sur le mandat est supportée.

Pour pouvoir proposer le prélèvement SEPA comme mode de paiement, vous devez demander un identifiant créancier. L’identifiant créancier est obligatoire pour toutes les transactions de prélèvement SEPA. Il permet aux consommateurs de gérer plus facilement leurs mandats avec les marchands. Le prélèvement SEPA supporte la configuration des champs demandant le nom et l’adresse du créancier sur le mandat.

Pour obtenir l’identifiant créancier, les démarches à suivre varient selon les réglementations locales. Selon le pays d’origine, le marchand doit adresser une demande d’identifiant créancier auprès de l’autorité fiscale, locale ou auprès d’un autre organisme.

En Allemagne, le marchand doit faire une demande d’identifiant créancier auprès de la Banque fédérale d’Allemagne. Pour en savoir plus sur la démarche à suivre pour demander un identifiant créancier, consultez ce site: [http://www.bundesbank.de](https://www.bundesbank.de/en/tasks/payment-systems/sepa/creditor-identifier).

En Autriche, le marchand doit faire une demande d’identifiant créancier auprès de la Banque nationale d’Autriche. Pour en savoir plus sur la démarche à suivre pour demander un identifiant créancier en Autriche, consultez ce site: [www.oenb.at](https://www.oenb.at/meldewesen/meldebestimmungen/stammdaten/creditor-id.html).

## Action de paiement

Deux actions de paiement différentes sont possibles avec le mode de paiement Prélèvement SEPA:

**1. Autorisation:** Les paiements des commandes ne sont pas capturés/facturés mais seulement autorisés par le consommateur, donc réservés uniquement. Pour les transactions de débit, vous devez confirmer/capturer le montant manuellement.

- Cette action de paiement du mode de paiement Prélèvement SEPA déclenche le type de transaction **autorisation.**

**2. Achat:** Les paiements des commandes sont capturés/facturés automatiquement.

- Cette action de paiement du mode de paiement Prélèvement SEPA déclenche le type de transaction **débit.**

Pour les paiements par prélèvement SEPA, une notification de prélèvement SEPA dûment remplie est obligatoire. Par conséquent, les paiements par prélèvement SEPA affichent le statut **En attente** pendant au moins deux jours.

## Code BIC activé

Définissez ce champ sur **Oui** pour afficher un champ de saisie du code BIC du consommateur lors de la finalisation de la commande. Dans ce cas, _ce champ doit être saisi par le consommateur._

## Envoyer des informations supplémentaires

Si ce champ est défini sur **Oui,** des données supplémentaires seront envoyées pour la prévention de la fraude. Ces renseignements complémentaires incluent l’adresse de facturation/livraison, le panier de commande et le descripteur.

# Opérations de traitement ultérieur prises en charge

1. Sélectionnez **Ventes/Commandes** pour accéder aux opérations de traitement ultérieur:
   ![PostPro_Step1](img/Credit_Agricole_Post_Processing_1.png)</br>

   [![Transaction_table](img/thumbs/Credit_Agricole_Sales_Orders_Table_ed_scal.png)](img/Credit_Agricole_Sales_Orders_Table_ed.png) </br>

2. Cliquez sur **Vue** dans la colonne **Action** pour afficher les détails de la commande. Toutes les opérations de traitement ultérieur disponibles sont affichées, par ex.: </br>
   [![Transaction_details](img/thumbs/Credit_Agricole_Order_Account_Information_Status_Pending_Payment_ed_scal.png)](img/Credit_Agricole_Order_Account_Information_Status_Pending_Payment_ed.png) </br>

En fonction de vos paramètres **Action de paiement,** il existe différentes options pour les opérations de traitement ultérieur Prélèvement SEPA:

## Action de paiement: **autorisation**

**1. Capture de données:** Déclenche le type de transaction **débit.** Le paiement sera capturé/facturé.

**2. Remboursement:** Déclenche le type de transaction **virement SEPA.** Le paiement/la facture sera remboursé.

L'option **Capture partielle/Remboursement partiel** est également disponible. Il est possible de faire une **Capture partielle/Remboursement partiel** jusqu'à la capture complète ou le remboursement total du paiement.

## Action de paiement: **achat**

**1. Remboursement:** Déclenche le type de transaction **virement SEPA.** Le paiement/la facture sera remboursé.

L’option **Remboursement partiel** est également disponible. Il est possible de faire un **Remboursement partiel** jusqu’au remboursement complet du paiement.

Le prélèvement SEPA prend en charge l’opération de traitement ultérieur **Remboursement** par virement SEPA. Pour en savoir davantage sur l’activation et la configuration des remboursements par prélèvement SEPA, reportez-vous à la page [Virement SEPA](Modes-De-Paiement-Virement-SEPA).

Allez sur la page [Opérations de traitement ultérieur](Opérations-de-traitement-ultérieur) pour accéder au guide étape par étape pour les types de transaction **annulation,** **capture de données** et **remboursement.**

---

Veuillez noter que la gestion des stocks n’est pas incluse dans les opérations de traitement ultérieur de l’extension Crédit Agricole, elle est uniquement disponible dans la gestion des commandes Magento 2.
