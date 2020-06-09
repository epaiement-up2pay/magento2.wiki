Cette extension est mise à jour et optimisée en permanence pour rester compatible avec la version Magento 2 actuelle et pour vous proposer tous les modes de paiement qu’apportent les solutions Crédit Agricole. Par conséquent, nous vous recommandons de mettre à jour l’extension avec la dernière version.

Les données sur les transactions et les entrées dans la base de données ne sont pas modifiées pendant la mise à jour.

Cette extension respecte les règles classiques de Magento. Avant la mise à jour, nous vous recommandons de créer une sauvegarde complète de l’écosystème de votre boutique comme copie de secours.

## Mettre à jour l’extension

1. Accédez au [répertoire racine](http://devdocs.magento.com/guides/v2.0/install-gde/basics/basics_docroot.html) de la boutique Magento 2, par exemple `cd /var/www/html/`

2. Mettre à jour le module via Composer :  
   `composer update`

3. Mettre à jour la base de données :  
   `php bin/magento setup:upgrade`

4. Exécutez le [compilateur](http://devdocs.magento.com/guides/v2.0/config-guide/cli/config-cli-subcommands-compiler.html) Magento 2:  
   `php bin/magento setup:di:compile`
   
   `php bin/magento cron:install`
  
   `php bin/magento indexer:reindex`

   `php bin/magento cache:flush`
