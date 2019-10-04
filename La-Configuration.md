## Configurer un mode de paiement

1. Sélectionnez **Boutiques/Configuration:**
   ![Configure_1](img/Credit_Agricole_Admin_Panel_Level1_full_config1.png)</br>

2. Allez sur **Ventes** et défilez jusqu’à **Modes de paiement:**
   ![Configure_2](img/Credit_Agricole_Admin_Panel_Level1_full_config2.png)</br>

3. Sélectionnez le mode de paiement que vous souhaitez configurer (par exemple Crédit Agricole PayPal).

### Options de configuration minimale

- **Activer/Désactiver** le mode de paiement.
- **Identifiant de compte marchand (MAID):**
  Entrez le **MAID** indiqué dans votre contrat Crédit Agricole. Vous recevez un **MAID** unique pour chaque mode de paiement.
- **Secret Key:**  
  Entrez la **Secret Key** indiquée dans votre contrat Crédit Agricole. Vous recevez une **Secret Key** unique pour chaque mode de paiement.
- **Désignation:**  
  Désignation du mode de paiement affiché durant la finalisation de la commande.
- **Ordre de tri:**</br>
  Permet de définir l’ordre d’affichage des modes de paiement pour le consommateur.
  Plus ce nombre est élevé, plus le mode de paiement apparaît en bas.
- **informations d’identification (nom d’utilisateur, mot de passe)** pour la connexion au serveur Crédit Agricole (passerelle de paiement Crédit Agricole):  
  - Vous recevrez vos identifiants après avoir conclu un contrat avec Crédit Agricole pour l’[activation](Activation).
  - Cliquez [ici](Test) pour tester les informations d’identification.

### Autorisation et capture de données

Deux actions de paiement sont généralement disponibles:

- **Autorisation:** Uniquement le montant sera autorisé. Vous devez le capturer manuellement par la suite.
- **Capture de données:** Le montant sera déposé immédiatement et automatiquement.

Selon le mode de paiement, vous pouvez exécuter soit:

- **Autorisation** et **Achat** ou
-  uniquement **Autorisation** ou
-  uniquement **Achat.**

Allez sur la page de configuration du mode de paiement en question pour une configuration supplémentaire du mode de paiement.
