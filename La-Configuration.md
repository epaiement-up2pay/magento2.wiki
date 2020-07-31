## Configurer un mode de paiement

1. Sélectionnez **Boutiques/Configuration :**<br/>
   ![Configure_1](img/Credit_Agricole_Admin_Panel_Level1_full_config1.png)<br/>

2. Allez sur **Ventes** et défilez jusqu’à **Modes de paiement :**<br/>
   ![Configure_2](img/Credit_Agricole_Admin_Panel_Level1_full_config2.png)<br/>

3. Sélectionnez le mode de paiement que vous souhaitez configurer (par exemple PayPal).

### Options de configuration minimale

- **Activer/Désactiver** le mode de paiement.
- **Identifiant de compte marchand (MAID) :**
  Entrez le **MAID** indiqué dans votre contrat Crédit Agricole. Vous recevez un **MAID** unique pour chaque mode de paiement.
- **Clé de cryptage (Secret Key) :**  
  Entrez la **clé de cryptage** indiquée dans votre contrat Crédit Agricole. Vous recevez une **clé de cryptage** unique pour chaque mode de paiement.
- **Désignation :**  
  Désignation du mode de paiement affiché durant la finalisation de la commande.
- **Ordre de tri :**<br/>
  Permet de définir l’ordre d’affichage des modes de paiement pour le consommateur.
  Plus ce nombre est élevé, plus le mode de paiement apparaît en bas.
- **Informations d’identification (nom d’utilisateur, mot de passe)** pour la connexion au serveur Crédit Agricole (passerelle de paiement Crédit Agricole) :  
  - Vous recevrez vos identifiants après avoir conclu un contrat avec Crédit Agricole pour l’[activation](Activation).
  - Cliquez [ici](Test) pour tester les informations d’identification.

### Autorisation et Achat

Deux actions de paiement sont généralement disponibles :

- **Autorisation :** Uniquement le montant sera autorisé. Vous devez le capturer manuellement par la suite.
- **Achat :** Le montant sera déposé immédiatement et automatiquement.

Selon le mode de paiement, vous pouvez exécuter soit :

- **Autorisation** et **Achat** ou
-  uniquement **Autorisation** ou
-  uniquement **Achat.**

Allez sur la page de configuration du mode de paiement en question pour une configuration supplémentaire du mode de paiement.

### Logos du mode de paiement

L’extension Crédit Agricole Magento 2 est équipée d'images par défaut des logos/icônes du mode de paiement. Vous pouvez les remplacer par vos propres images de mode de paiement :

1. **Exigence :** L’extension Crédit Agricole Magento 2 doit être [installée](Instructions-d'installation) sur votre serveur.
2. Sur votre serveur, allez à votre répertoire d'installation Magento 2.
3. Allez au sous-dossier ``view``/``frontend``/``web``/``images``.
4. Remplacez les logos/icônes qui s'y trouvent par les vôtres.
   - Utilisez les mêmes noms que pour les images par défaut.
   - Le format des images doit être ``.png``.
   - Vous trouverez les images par défaut dans le [répertoire de l’extension Crédit Agricole Magento 2](https://github.com/epaiement-up2pay/magento2/tree/master/view/frontend/web/images).

> _Une mise à jour de l’extension Crédit Agricole Magento 2 écrase toutes les images personnalisées avec la dernière version standard._  
> _Après une mise à jour, vous devez modifier de nouveau vos logos/icônes du mode de paiement._
