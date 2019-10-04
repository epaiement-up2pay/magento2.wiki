Le virement SEPA n’est pas un mode de paiement au sens traditionnel du terme. Il sert à exécuter l’action de paiement **Remboursement** pour les autres modes de paiement pris en charge: [iDEAL](Modes-De-Paiement-iDEAL), [Prélèvement SEPA](Modes-De-Paiement-Prélèvement-SEPA) et [Sofort.](Modes-De-Paiement-Sofort.)

Une configuration correcte du virement SEPA est requise pour pouvoir effectuer les remboursements avec les modes de paiement [iDEAL](Modes-De-Paiement-iDEAL), [Prélèvement SEPA](Modes-De-Paiement-Prélèvement-SEPA) et [Sofort.](Modes-De-Paiement-Sofort.)

# Configuration virement SEPA

1. Sélectionnez **Boutiques/Configuration.**

2. Allez sur **Ventes** et défilez jusqu’à **Modes de paiement.**

3. Sélectionnez **Crédit Agricole virement SEPA** pour ouvrir la page de configuration virement SEPA:</br>

[![Configuration virement SEPA](img/thumbs/Credit_Agricole_SEPA_Credit_Transfer_ed_scal.png)](img/Credit_Agricole_SEPA_Credit_Transfer_ed.png)

Le virement SEPA est utilisé pour effectuer un remboursement avec les modes de paiement [iDEAL](Modes-De-Paiement-iDEAL), [Prélèvement SEPA](Modes-De-Paiement-Prélèvement-SEPA) et [Sofort.](Modes-De-Paiement-Sofort.), par ex. pour rembourser le client si les articles livrés sont défectueux ou ne répondent pas aux attentes du client.

Les champs suivants sont _obligatoires:_

- **Identifiant de compte marchand (MAID)**
- **Secret Key**
- **Adresse du serveur Crédit Agricole (URL)**
- **Nom d’utilisateur**
- **Mot de passe**

_Remarque: Vous pouvez commander l’option **cross-MAID** (cross-payment-method referencing) et l’activer par le [support Crédit Agricole](Données-de-contact)._

# Opérations de traitement ultérieur prises en charge

Le type de transaction **Virement SEPA** est déclenché si vous cliquez sur le bouton **Remboursement.** Le paiement/la facture sera remboursé.

L’option **Remboursement** partiel est également disponible. Il est possible de faire un **Remboursement** partiel jusqu’au remboursement/capture complet du paiement.

Allez sur la page [Opérations de traitement ultérieur](Opérations-de-traitement-ultérieur) pour accéder au guide étape par étape pour les types de transaction **annulation,** **capture de données** et **remboursement.**

---

Veuillez noter que la gestion des stocks n’est pas incluse dans les opérations de traitement ultérieur de l’extension Crédit Agricole, elle est uniquement disponible dans la gestion des commandes Magento 2.
