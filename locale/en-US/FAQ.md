## Why does each new order get the status **Suspected Fraud**?
Order status **Suspected Fraud** means that the received payment notification from Crédit Agricole has potentially been manipulated.
If all your orders get this status, please check if your provided **Public Key** in **Stores/Configuration/Sales/Crédit Agricole Payment Processing Gateway/Settings** is the correct one.  
If you are unsure if your public key is correct, please remove the field content and save, as this disables certificate pinning.  

## Is there a way for order batch processing?
Magento 2 does not support batch processing, i.e. you cannot capture or refund more than one order at a time.  

For batch processing, consider Portail Smartpaiement Chargement des données en cours. Portail Smartpaiement Chargement des données en cours is a powerful tool for accessing and managing all kinds of transactions, business intelligence, and statistics.  
All post-processing operations performed in the Magento 2 admin panel appear in Portail Smartpaiement Chargement des données en cours, but not vice versa.

## What is an Offline Capture/Refund?

Magento 2 offers the options **Capture Offline** and **Refund Offline.** Both affect stock management but do not trigger cash flows. Amounts that have been captured/refunded offline cannot be captured/refunded online with the shop extension.  

*Note: We strongly recommend to avoid this option.*

## Which Magento 2 features are not supported by the Crédit Agricole Magento 2 Extension?
Unfortunately, the extension does currently not support
- multistore and multishipping functionality,
- onepage checkout, and
- discount handling.
