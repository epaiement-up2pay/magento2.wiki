### Paiement sur facture

Avec le mode de paiement Paiement sur facture, le paiement est effectué à la réception des marchandises ou services. Les articles commandés sont expédiés avec la facture ou la facture est envoyée par courriel au consommateur immédiatement après la passation de commande ou les deux en même temps. Les conditions de paiement (par ex. IBAN/BIC du marchand, date d’échéance) sont généralement indiquées sur la facture.

### Paiement à l’avance

Avec le mode de paiement Paiement à l’avance, le consommateur passe une commande et règle le paiement après avoir reçu les données de paiement du marchand (IBAN/BIC, date d’échéance). Lorsque la transaction est terminée, le marchand livre les marchandises ou services. L’achat est déjà soldé à la livraison.

---

Qu’un marchand décide d’attendre le paiement ou livre immédiatement les marchandises/services dépend de la logique du mode de paiement du marchand. Cela ne joue aucun rôle dans le système Crédit Agricole; la logique de traitement des paiements est identique dans les deux cas.

---

# Configuration Paiement sur facture / Paiement à l’avance

1. Sélectionnez **Boutiques/Configuration.**

2. Allez sur **Ventes** et défilez jusqu’à **Modes de paiement.**

3. Sélectionnez **Crédit Agricole Paiement sur facture / Paiement à l’avance** pour ouvrir la page de configuration Paiement sur facture / Paiement à l’avance: </br>

[![Configuration Paiement sur facture / Paiement à l’avance](img/thumbs/Credit_Agricole_POI_PIA_ed_scal.png)](img/Credit_Agricole_POI_PIA_ed.png)

## Envoyer des informations supplémentaires

Si ce champ est défini sur **Oui,** des données supplémentaires seront envoyées pour la prévention de la fraude. Ces renseignements complémentaires incluent l’adresse de facturation/livraison, le panier de commande et le descripteur.

## Paiement

Définissez **Paiement** sur

- Paiement sur facture ou sur
- Paiement à l’avance.

Les transactions avec le mode de paiement Paiement sur facture / Paiement à l’avance ne permettent que l’action de paiement **Autorisation** qui déclenche le type de transaction **autorisation** du mode de paiement Paiement sur facture / Paiement à l’avance.

Les transactions réussies (p. ex. les paiements de commandes) ne sont pas encore confirmées, mais le consommateur reçoit une facture contenant la référence de transaction et les coordonnées bancaires du marchand. Dès que le consommateur a transféré avec succès le montant dû, la transaction sera capturée.

# Opérations de traitement ultérieur prises en charge

1. Sélectionnez **Ventes/Commandes** pour accéder aux opérations de traitement ultérieur:
   ![PostPro_Step1](img/Credit_Agricole_Post_Processing_1.png)</br>

   [![Transaction_table](img/thumbs/Credit_Agricole_Sales_Orders_Table_ed_scal.png)](img/Credit_Agricole_Sales_Orders_Table_ed.png) </br>

2. Cliquez sur **Vue** dans la colonne **Action** pour afficher les détails de la commande. Toutes les opérations de traitement ultérieur disponibles sont affichées, par ex.:</br>
   [![Transaction_details](img/thumbs/Credit_Agricole_Order_Account_Information_Status_Pending_Payment_ed_scal.png)](img/Credit_Agricole_Order_Account_Information_Status_Pending_Payment_ed.png) </br>

Les modes de paiement Paiement sur facture / Paiement à l’avance prennent en charge l’opération de traitement ultérieur **Annuler.**

**Annuler:** Déclenche le type de transaction **annulation-autorisation.** Le paiement sera annulé.

Allez sur la page [Opérations de traitement ultérieur](Opérations-de-traitement-ultérieur) pour accéder au guide étape par étape pour les types de transaction **annulation,** **capture de données** et **remboursement.**

---

Veuillez noter que la gestion des stocks n’est pas incluse dans les opérations de traitement ultérieur de l’extension Crédit Agricole, elle est uniquement disponible dans la gestion des commandes Magento 2.
