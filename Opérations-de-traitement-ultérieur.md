L’extension Crédit Agricole Magento 2 supporte

- annulation de paiement (void),
- capture de données et remboursement du montant total,
- capture de données partielle et remboursement partiel.

## Annuler un paiement

Une fois le paiement effectué avec l’action de paiement **Autorisation,** il est possible d’annuler les paiements.

1. Sélectionnez **Ventes/Commandes sur votre panneau admin Magento 2.** La liste de toutes les commandes s’affiche:
   ![Annulation](img/Credit_Agricole_Post_Processing_1.png) </br>

2. Cliquez sur **Vue** pour ouvrir la commande que vous souhaitez annuler.

3. Cliquez sur **Annuler** sur la page **Informations sur la commande et le compte:**

   [![Voiding_3](img/thumbs/Credit_Agricole_Voiding_3_ed_scal.png)](img/Credit_Agricole_Voiding_3_ed.png)</br>

4. Une fenêtre contextuelle s’affiche - confirmez votre action.
   ![Voiding_4](img/Credit_Agricole_Voiding_4_ed.png)</br>

5. Allez sur **Transactions.** Le **type de transaction** devrait avoir le statut **Annulé:**

   [![Voiding_5](img/thumbs/Credit_Agricole_Voiding_5_ed_scal.png)](img/Credit_Agricole_Voiding_5_ed.png)</br>

   _Remarque: Uniquement la transaction est annulée. Le stock reste inchangé._

6. Annulez au besoin la commande pour retrouver l’état de stock initial. </br>Retournez à la page **Informations sur la commande et le compte** et cliquez sur **Annuler:**

   [![Voiding_6](img/thumbs/Credit_Agricole_Voiding_6_ed_scal.png)](img/Credit_Agricole_Voiding_6_ed.png)</br>

## Capturer un paiement

Une fois le paiement effectué avec l’action de paiement **Autorisation,** le paiement n’est pas encore capturé/facturé.
Pour capturer manuellement le paiement, vous devez créer une facture pour votre commande:

1. Sélectionnez **Ventes/Commandes sur votre panneau admin Magento 2.** La liste de toutes les commandes s’affiche:  
   ![PostPro_Step1](img/Credit_Agricole_Post_Processing_1.png) </br>

2. Cliquez sur **Vue** pour ouvrir la commande que vous souhaitez capturer.

3. Cliquez sur **Facturer** sur la page **Informations sur la commande et le compte:**

   [![Capturing_3](img/thumbs/Credit_Agricole_Capturing_3_ed_scal.png)](img/Credit_Agricole_Capturing_3_ed.png)</br>

4. Pour une capture partielle, définissez certains champs à la quantité souhaitée.

5. Dans la liste déroulante **Montant**, sélectionnez le **Montant: Capture de données en ligne** et cliquez sur **Envoyer la facture:**  
   [![Capturing_5](img/thumbs/Credit_Agricole_Capturing_5_ed_scal.png)](img/Credit_Agricole_Capturing_5_ed.png)</br>

   _Remarque: Vous devez toujours sélectionner **Capture de données en ligne.** **Capture de données hors ligne** n’entraîne que la diminution de votre stock sans déclencher de paiement._

6. Dès que la capture de données en ligne est effectuée, la facture aura le statut **Payé** sur la page **Factures:**
   [![Capturing_6](img/thumbs/Credit_Agricole_Capturing_6_ed_scal.png)](img/Credit_Agricole_Capturing_6_ed.png)</br>

## Rembourser un paiement

Les paiements capturés/facturés peuvent être remboursés avec une **note de crédit.** La note de crédit doit être créée sur une facture précise. Sinon, la note de crédit sera traitée hors ligne et non via la passerelle de paiement Crédit Agricole.

1. Sélectionnez **Ventes/Factures sur votre panneau admin Magento 2.** La liste de toutes les factures s’affiche:
   ![Remboursement](img/Credit_Agricole_Post_Processing_1.png) </br>

2. Cliquez sur **Vue** pour ouvrir la facture que vous souhaitez capturer.

3. Cliquez sur **Note de crédit** sur la page \*\*Informations sur la commande et le compte.
   [![Refunding_3](img/thumbs/Credit_Agricole_Refunding_3_ed_scal.png)](img/Credit_Agricole_Refunding_3_ed.png)</br>

4. Pour un remboursement partiel, définissez certains champs à la quantité souhaitée.

5. Pour les paiements déjà capturés/facturés, utilisez le bouton **Remboursement:**
   [![Refunding_5](img/thumbs/Credit_Agricole_Refunding_5_ed_scal.png)](img/Credit_Agricole_Refunding_5_ed.png)</br>

   _Remarque: Vous devez toujours sélectionner **Remboursement.** **Le remboursement hors ligne** modifiera votre stock sans déclencher de paiement._

6. Dès que le remboursement en ligne est effectué, la note de crédit aura le statut **Remboursé** sur la page **Notes de crédit:**
   [![Refunding_6](img/thumbs/Credit_Agricole_Refunding_6_ed_scal.png)](img/Credit_Agricole_Refunding_6_ed.png)</br>
