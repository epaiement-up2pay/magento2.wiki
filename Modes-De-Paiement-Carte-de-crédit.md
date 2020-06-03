La carte de crédit est l’un des modes de paiement les plus fréquemment utilisés dans le monde. Elle permet au consommateur (détenteur de la carte) d’acheter des marchandises et services en utilisant une carte de crédit (virtuelle).

# Configuration Carte de crédit

1. Sélectionnez **Boutiques/Configuration.**

2. Allez sur **Ventes** et défilez jusqu’à **Modes de paiement.**

3. Sélectionnez **Crédit Agricole Carte de crédit** pour ouvrir la page de configuration Carte de crédit :

[![Configuration Carte de crédit ](img/thumbs/Credit_Agricole_magento2-ee-creditcard-wpp_scal.png)](img/Credit_Agricole_magento2-ee-creditcard-wpp.png) </br>

## Envoyer des informations supplémentaires

Si ce champ est défini sur **Oui,** des données supplémentaires seront envoyées pour la prévention de la fraude. Ces renseignements complémentaires incluent l’adresse de facturation/livraison, le panier de commande et le descripteur.

## Plafonds avec et sans 3D Secure

En fonction de la valeur de la commande, vous devrez envisager de réduire les risques de non-paiement et simplifier le processus de paiement. Par conséquent, l’extension permet de configurer des plafonds avec et sans 3D Secure.

Les paramètres des valeurs plafond définies ici doivent correspondre aux valeurs plafond définies dans votre contrat acquéreur. Les paramètres du contrat d’acquisition ne peuvent pas être annulés par les paramètres de l’extension.

Les six exemples ci-après vous aident à définir les plafonds en fonction de la valeur de la <br/> commande : <br/>
[![Paramètres de configuration 3D](img/thumbs/pm/creditcard/creditcard-ssl-3d-new_700px.png)](img/pm/creditcard/creditcard-ssl-3d-new.png)

## Action de paiement

Deux actions de paiement différentes sont possibles avec le mode de paiement Carte de crédit :

**1. Autorisation :** Les paiements des commandes ne sont pas capturés/facturés mais seulement autorisés par le consommateur, donc réservés uniquement. Pour les transactions de débit, vous devez confirmer/capturer le montant manuellement.

- Cette action de paiement du mode de paiement Carte de crédit déclenche le type de transaction **autorisation.**
- La commande créée dans la gestion des commandes Magento 2 aura le statut **Autorisé.**

**2. Achat :** Définit l’action de paiement sur **Achat** pour facturer automatiquement les paiements des commandes.

- Cette action de paiement du mode de paiement Carte de crédit déclenche le type de transaction **achat.**
- La commande créée dans la gestion des commandes Magento 2 aura le statut **En cours de traitement.**

## Indicateur de défi

Utilisez cette fonction pour définir votre préférence concernant la soumission ou non de chaque transaction par carte de crédit à une [authentification forte du client (SCA)](https://doc.wirecard.com/CreditCard_3DS2.html#CreditCard_PSD2_SCA).

> _La [**D**irective sur les **S**ervices de **P**aiement 2 (DSP2)](https://doc.wirecard.com/CreditCard_3DS2.html#CreditCard_PSD2) a pour but de réduire la fraude dans le secteur européen de l’e-commerce. Elle rend la SCA obligatoire pour les paiements en ligne initiés par le consommateur._

Options disponibles :

* **Pas de préférence** (par défaut).
* **Aucun défi demandé :** Sélectionnez cette option si vous ne voulez pas demander une SCA pour chaque transaction par carte de crédit. Si cette option est sélectionnée, il peut y avoir un taux de change plus élevé mais également une augmentation du risque de fraude.

  > _Aucun transfert de responsabilité n’a lieu._

* **Défi demandé :** Sélectionnez cette option pour demander une SCA pour chaque transaction par carte de crédit. Si cette option est sélectionnée, cela peut réduire la fraude mais également entraîner un taux de change plus faible.

## Paiement en un clic

Les paiements par carte de crédit avec l’extension Crédit Agricole prennent en charge les _paiements récurrents,_ permettant au consommateur de procéder au règlement sans avoir à saisir de nouveau les données de sa carte de crédit.

1. Sélectionnez **Boutiques/Configuration.**

2. Allez sur **Ventes** et défilez jusqu’à **Modes de paiement.**

3. Sélectionnez **Crédit Agricole Paiement en un clic** pour activer le paiement en un clic :

![Configuration Carte de crédit](img/Credit_Agricole_One_Click_Checkout_ed.png) </br>

Si cette option est **Activée,** le consommateur sera invité à enregistrer les données de sa carte de crédit pour une utilisation ultérieure.

**Le paiement par carte de crédit** figurera dans la liste des modes de paiement disponibles lorsque le consommateur procédera au règlement la prochaine fois. Les données de la carte de crédit ne doivent pas être modifiées et peuvent être supprimées à tout moment.


# Limite de caractères pour les données du titulaire de carte

Le traitement par carte de crédit peut rencontrer une erreur si certaines données du titulaire de carte dépassent la limite maximum de caractères.

Pour éviter tous problèmes de traitement, configurez Magento 2 pour limiter le nombre de caractères pour les champs de saisie suivants :

<table>
<tr>
 <th colspan="2">Champs</th>
 <th>Taille</th>
</tr>
<tr>
 <td rowspan="4">Account Holder</td>
 <td>Email Address</td>
 <td>64</td>
</tr>
<tr>
 <td>First Name</td>
 <td>32</td>
</tr>
<tr>
 <td>Last Name</td>
 <td>50</td>
</tr>
<tr>
 <td>Phone Number</td>
 <td>32</td>
</tr>
<tr>
 <td rowspan="7">Billing Address / Shipping Address </td>
 <td>Street Address 1</td>
 <td>50</td>
</tr>
<tr>
 <td>Street Address 2</td>
 <td>50</td>
</tr>
<tr>
 <td>Street Address 3</td>
 <td>50</td>
</tr>
<td>City</td>
<td>50</td>
</tr>
<tr>
<td>State / Province</td>
<td>3</td>
</tr>
<tr>
<td>ZIP / Postal Code</td>
<td>16</td>
</tr>
<td>Country</td>
<td>2</td>
</tr>
</table>

# Opérations de traitement ultérieur prises en charge

1. Sélectionnez **Ventes/Commandes** pour accéder aux opérations de traitement ultérieur :
   ![PostPro_Step1](img/Credit_Agricole_Post_Processing_1.png)</br>

   [![Transaction_table](img/thumbs/Credit_Agricole_Sales_Orders_Table_ed_scal.png)](img/Credit_Agricole_Sales_Orders_Table_ed.png) </br>

2. Cliquez sur **Vue** dans la colonne **Action** pour afficher les détails de la commande. Toutes les opérations de traitement ultérieur disponibles sont affichées, par ex. : </br>
   [![Transaction_details](img/thumbs/Credit_Agricole_Order_Account_Information_Status_Processing_ed_scal.png)](img/Credit_Agricole_Order_Account_Information_Status_Processing_ed.png) </br>

En fonction de vos paramètres **Action de paiement,** il existe différentes options pour les opérations de traitement ultérieur par carte de crédit :

## Action de paiement : **autorisation**

**1. Annulation :** Déclenche le type de transaction **annulation-autorisation.** Le paiement sera annulé.

**2. Capture de données :** Déclenche le type de transaction **capture de données-autorisation.** Le paiement sera capturé/facturé.

**3. Remboursement :** Déclenche le type de transaction **remboursement-capture de données.** Le paiement/la facture sera remboursé.

L'option **Capture partielle/Remboursement partiel** est également disponible. Il est possible de faire une **Capture partielle/Remboursement partiel** jusqu'à la capture complète ou le remboursement total du paiement.

## Action de paiement : **achat**

**1. Remboursement :** Déclenche le type de transaction **remboursement-achat.** Le paiement/la facture sera remboursé.

L’option **Remboursement partiel** est également disponible. Il est possible de faire un **Remboursement partiel** jusqu’au remboursement complet du paiement.

Allez sur la page [Opérations de traitement ultérieur](Opérations-de-traitement-ultérieur) pour accéder au guide étape par étape pour les types de transaction **annulation,** **capture de données** et **remboursement.**

---

Veuillez noter que la gestion des stocks n’est pas incluse dans les opérations de traitement ultérieur de l’extension Crédit Agricole, elle est uniquement disponible dans la gestion des commandes Magento 2.
