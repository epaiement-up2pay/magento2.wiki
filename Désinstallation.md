La désinstallation supprime tous les composants de l’extension. Cependant, la désinstallation ne modifie pas les données sur les transactions et les entrées dans la base de données.

Cette extension respecte les règles classiques de Magento 2. Créez une sauvegarde complète de l’écosystème de votre boutique comme copie de secours avant de désinstaller l’extension.

## Configuration requise

Assurez-vous que Composer est installé et disponible dans votre PATH.</br>
Ce point est important car `module magento:uninstall` exécute `composer remove`.

## Désinstaller l’extension

Si l’extension Crédit Agricole Magento 2 a été installée via Composer comme nous le recommandons, vous pouvez la désinstaller avec la commande standard Magento :

1. Accédez au [répertoire racine](http://devdocs.magento.com/guides/v2.0/install-gde/basics/basics_docroot.html) de la boutique Magento 2, par exemple `cd /var/www/html/`.

<!-- Start exclusion -->
2. Exécutez `php bin/magento module:uninstall --backup-db CreditAgricole_PaymentGateway`.
<!-- Stop exclusion -->

Vous trouverez des informations supplémentaires concernant la « Désinstallation de modules » sur la page [Magento DevDocs](http://devdocs.magento.com/guides/v2.0/install-gde/install/cli/install-cli-uninstall-mods.html).

---

Après suppression, l’extension Crédit Agricole Magento 2, à savoir les modes de paiement Crédit Agricole, ne s’affiche plus dans votre panneau admin Magento 2.

_Après suppression, il n’est plus possible d’effectuer des opérations de traitement ultérieur._

Cependant, étant donné que la désinstallation ne modifie pas la base de données des transactions, vous pouvez effectuer des opérations de traitement ultérieur après avoir réinstallé et reconfiguré l’extension.
Toutes les opérations de traitement ultérieur sont disponibles pour chaque transaction effectuée, peu importe qu’un mode de paiement soit activé ou non.
