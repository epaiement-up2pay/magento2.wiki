## Pourquoi chaque nouvelle commande est affectée du statut **Fraude potentielle** ?

Le statut **Fraude potentielle** signifie que la notification de paiement reçue de Crédit Agricole pourrait être manipulée.
Si toutes vos commandes sont affectées de ce statut, vérifiez si votre **Clé publique** fournie est correcte dans **Boutiques/Configuration/Ventes/Passerelle de paiement Crédit Agricole/Paramètres.**  
Si vous n’êtes pas sûr que votre clé publique est correcte, supprimez le contenu du champ et sauvegardez pour désactiver le certificate pinning.

## Est-il possible d’effectuer un processus de traitement des commandes par lots ?

Magento 2 ne supporte le traitement par lots, c’est-à-dire vous ne pouvez pas capturer ou rembourser plus d’une commande à la fois.

Pour le traitement par lots, utilisez le Portail Smartpaiement Chargement des données en cours. Le Portail Smartpaiement Chargement des données en cours est un outil performant pour accéder et gérer tous types de transaction, de business intelligence et de statistiques.  
Toutes les opérations de traitement ultérieur effectuées dans le panneau admin Magento 2 s’affichent dans le Portail Smartpaiement Chargement des données en cours, mais pas l’inverse.

## Que signifie capture de données/remboursement hors ligne?

Les options **Capture de données hors ligne** et **Remboursement hors ligne** sont disponibles dans Magento 2. Les deux options modifient le stock mais ne déclenchent pas un mouvement de paiement. Les montants capturés/remboursés hors ligne ne peuvent pas être capturés/remboursés en ligne avec l’extension de boutique.

_Remarque: Nous vous recommandons vivement ne pas utiliser cette option._

## Quelles fonctionnalités de Magento 2 ne sont pas prises en charge par l’extension Crédit Agricole Magento 2 ?

Malheureusement, l’extension ne prend actuellement pas en charge

- la fonctionnalité multi-enseignes et multi-expéditions,
- la finalisation de la commande en une seule page et
- la gestion des remises.

## Pourquoi ma commande a-t-elle encore le statut **Paiement en attente** ?

- Aucune tâche Cron n’est en cours.

  > _Pour vérifier si des tâches Cron sont en cours, accédez aux journaux Magento 2 dans votre répertoire d'installation Magento 2 sous `var/log/system.log`. Si des tâches Cron sont en cours, vous trouverez des entrées intitulées « CréditAgricoleTransactionUpdater »._

  Si aucune tâche Cron n’est en cours, vérifiez si vous avez correctement suivi les [instructions d'installation](Installation).

- L’extension n’a pas encore reçu de notification de paiement de la passerelle de paiement Crédit Agricole.

  > _La passerelle de paiement Crédit Agricole traite certaines demandes de paiement de manière asynchrone. Votre commande ne sera pas mise à jour dans sa version finale tant que vous n’avez pas reçu de notification de paiement de la passerelle de paiement Crédit Agricole._

  Revérifiez ultérieurement le statut.

## Pourquoi ma commande a-t-elle encore le statut **Paiement en attente** bien qu'une transaction pour cette commande ait le statut **Commander** ?

Le statut **Commander** ne reflète pas le statut final de la transaction. Les transactions avec le statut **Commander** sont utilisées pour vérifier si une notification de paiement est déjà disponible.

Votre commande peut encore avoir le statut **Paiement en attente** car l’extension n’a pas encore reçu de notification de paiement de la passerelle de paiement Crédit Agricole.

> _La passerelle de paiement Crédit Agricole traite certaines demandes de paiement de manière asynchrone. Votre commande ne sera pas mise à jour dans sa version finale tant que vous n’avez pas reçu de notification de paiement de la passerelle de paiement Crédit Agricole._

Revérifiez ultérieurement le statut.

## Pourquoi je n’arrive pas à trouver une facture pour certaines de mes commandes ?

- Échec du traitement des transactions.

- Les transactions n'ont pas encore été capturées.

  > _La facture pour une commande est créée lors de la [capture](Post‐Processing-Operations-Workflow)._
  
## Que dois-je prendre en compte si j’attends un grand volume de transactions ?

Si vous attendez un grand volume de transactions pouvant dépasser la capacité de votre infrastructure, vous devez envisager une réduction de l'intervalle de consultation actuel.

Par défaut, les tâches Cron sont planifiées toutes les 15 minutes pour vérifier si une notification de paiement est disponible. Cela signifie qu'un contrôle est effectué et que le statut de la transaction est mis à jour en conséquence sur l’heure, à et quart, à et demie et à moins le quart.

Vous pouvez réduire l'intervalle de consultation de deux manières :

- Allez à `magento2-ee/etc/crontab.xml` et configurez une nouvelle valeur pour `schedule` :

  ```
  <config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="urn:magento:module:Magento_Cron:etc/crontab.xsd">
  <group id="default">
  <job name="credit-agricole-update-payments" instance="Crédit-Agricole\ElasticEngine\Gateway\Model\TransactionUpdater" method="run">
  <schedule>*/15 * * * *</schedule>
  </job>
  </group>
  </config>
  ```

- Accédez au panneau admin Magento 2 et réduisez l'intervalle de consultation comme décrit [ici](https://www.mageplaza.com/kb/how-to-configure-cronjob-schedule-tasks-magento-2.html).
  