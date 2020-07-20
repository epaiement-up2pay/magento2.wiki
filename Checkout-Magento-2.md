## Configuration de la page de paiement Magento 2

Le paiement Magento 2 comprend deux étapes :

- **Livraison**
- **Examen et paiements**

Par défaut, **Livraison** affiche les champs de saisie / informations ci-après :

1. Adresse de livraison (adresse e-mail incl.)
2. Résumé de la commande

[![Page de paiement Magento 2 - Livraison](img/thumbs/Credit_Agricole_1_checkout_shipping_scal.png)](img/Credit_Agricole_1_checkout_shipping.png)

**Examen et paiements** affiche les informations suivantes :

1. [Mode de paiement](Accueil#modes-de-paiement-acceptés) sélectionné
2. Adresse de livraison/facturation
3. Résumé de la commande

![Page de paiement Magento 2 – Examen et paiements](img/Credit_Agricole_1_checkout_review_ed.png)

### Adresse de livraison

**Champs disponibles :**</br>

1. Adresse e-mail (\*)
2. Prénom (\*)
3. Nom (\*)
4. Entreprise
5. Rue (ligne d’adresse 1) (\*)
6. Rue (ligne d’adresse 2)
7. Rue (ligne d’adresse 3)
8. Ville (\*)
9. État/Province (\*) - non requis pour l’Autriche
10. Code postal (\*)
11. Pays (\*)
12. Numéro de téléphone

> _Les champs suivis d'un astérisque (\*) sont obligatoires pour un paiement 3D Secure 2. Ils sont **obligatoires** par défaut._ <br/>

Par défaut, l’adresse de livraison est configurée comme adresse de facturation. Si l’adresse de livraison et l’adresse de facturation sont différentes, les consommateurs peuvent afficher des champs de saisie supplémentaires en décochant la case **Mon adresse de facturation et mon adresse de livraison sont identiques.**<br/>

![Utiliser l’adresse de livraison](img/Credit_Agricole_1_checkout_review_checkbox_ed_2.png)

### Adresse de facturation

**Champs disponibles :**<br/>

1. Prénom (\*)
2. Nom (\*)
3. Entreprise
4. Rue (ligne d’adresse 1) (\*)
5. Rue (ligne d’adresse 2)
6. Rue (ligne d’adresse 3)
7. Ville (\*)
8. État/Province (\*) - non requis pour l’Autriche
9. Code postal (\*)
10. Pays (\*)
11. Numéro de téléphone

> _Les champs suivis d'un astérisque (\*) sont obligatoires pour un paiement 3D Secure 2. Ils sont **obligatoires** par défaut._ <br/>

### Modifier les champs de paiement obligatoires/non obligatoires

1. Pour définir certains champs d’adresses comme obligatoires ou facultatifs, sélectionnez **Boutiques / Configuration** dans l’écran d’administration de votre boutique.
2. Allez à **Clients** puis à **Configuration client.**
3. Ouvrez la section **Options de nom et d’adresse.**
4. Définissez les champs spécifiques sur **Non,** **Facultatif** ou **Obligatoire.**
5. Cliquez sur **Enregistrer config.** pour enregistrer les modifications.

[![Modifier les champs de paiement obligatoires](img/thumbs/Credit_Agricole_5_required_checkout_fields_ed_scal.png)](img/Credit_Agricole_5_required_checkout_fields_ed.png)

### Paiement invité

1. Pour activer/désactiver la fonction **Paiement invité,** sélectionnez **Boutiques / Configuration** dans l’écran d’administration de votre boutique.
2. Allez à **Ventes** puis à **Paiement.**
3. Ouvrez la section **Options de paiement.**
4. **Autoriser le paiement invité :**

  - Décochez la case **Utiliser la valeur du système.**
  - Définissez le champ sur **Oui** ou **Non.**

5. Cliquez sur **Enregistrer config.** pour enregistrer les modifications.

[![Activer/désactiver le paiement invité](img/thumbs/Credit_Agricole_3_guest_checkout_ed_scal.png)](img/Credit_Agricole_3_guest_checkout_ed.png)

### Conditions générales de vente

Les **conditions générales de vente** sont désactivées par défaut. Vous pouvez les activer dans l’écran d’administration de votre boutique :

1. Sélectionnez **Boutiques / Configuration.**
2. Allez à **Ventes** puis à **Paiement.**
3. Ouvrez la section **Options de paiement.**
4. Définissez le champ **Activer les conditions générales de vente** sur **Oui.**
5. Cliquez sur **Enregistrer config.** pour enregistrer les modifications.

[![Activer/désactiver les conditions générales de vente](img/thumbs/Credit_Agricole_3_guest_checkout_enable-terms&conditions_ed_scal.png)](img/Credit_Agricole_3_guest_checkout_enable-terms&conditions_ed.png)

Vous pouvez aussi ajouter des conditions personnalisées sur votre page de paiement :

1. Sélectionnez **Boutiques/Conditions générales de vente.**
2. Ajoutez une condition personnalisée en cliquant sur **Ajouter une nouvelle condition** et en modifiant les valeurs souhaitées.

[![Ajouter une condition personnalisée](img/thumbs/Credit_Agricole_6_custom_condition_ed_scal.png)](img/Credit_Agricole_6_custom_condition_ed.png)

### Personnalisation du paiement

Dans Magento 2, vous pouvez personnaliser le paiement de plusieurs manières. Visitez [Magento DevDocs](https://devdocs.magento.com/guides/v2.3/howdoi/checkout/checkout_overview.html) pour plus d’informations.
