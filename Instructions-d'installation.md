## Configuration requise

Installer/activer votre serveur Web :

- Serveur Web (par ex. Apache)
- PHP 5.6+
- Base de données (par ex. MySQL)
- Magento 2
- Git
- Composer

Installez les bibliothèques/modules PHP suivants :

- simplexml
- cURL
- ZIP
- zlib
- GD Library
- mcrypt
- mbstrings
- XML
- Intl
- DOM
- Hash
- OpenSSL
- soap
- spl
- json
- iconv

Nous vous recommandons également d’ajouter Composer à votre PATH, par exemple <br/>
`apt-get install -y git`  
`curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer`

## Installer l’extension
1. Accédez au [répertoire racine](http://devdocs.magento.com/guides/v2.0/install-gde/basics/basics_docroot.html) de la boutique Magento 2, par exemple `cd /var/www/html/`

<!--Start exclusion -->
2. Ajoutez la dépendance via Composer : <br/>
   `composer require epaiement-up2pay/magento2` <br/>

    Composer ajoute à présent les fichiers de l’extension dans le dossier _fournisseur._ L’extension Crédit Agricole Magento 2 est installée mais désactivée.
<!-- Stop exclusion -->
3. Activez l’extension et mettez à jour le schéma de base de données :  
   `php bin/magento setup:upgrade`

4. Exécutez le [compilateur](http://devdocs.magento.com/guides/v2.0/config-guide/cli/config-cli-subcommands-compiler.html) Magento 2 :<br/>
   `php bin/magento setup:di:compile`

   `php bin/magento cron:install`

   `php bin/magento indexer:reindex`

   `php bin/magento cache:flush`<br/>
   (si vous exécutez cette commande comme utilisateur root, assurez-vous d’avoir les droits d’accès aux dossiers)

   > _Assurez-vous que les tâches Cron sont exécutés. Selon votre système d’exploitation, ceci peut être réalisé avec_ `service cron reload` _et_ `service cron start`

5. Pour vérifier si l’installation a réussi, tapez la commande `php bin/magento module:status`

   La commande fournit la liste des extensions activées _CreditAgricole_PaymentGateway._

   * Vous pouvez également consulter le fichier `app/etc/config.php` et voir les extensions activées. Si l’extension Crédit Agricole Magento 2 est activée, le fichier contient une entrée comme celle-ci *CreditAgricole_PaymentGateway => 1*

6. L’extension est pré-configurée avec les données de test par défaut, ce qui vous permet d’effectuer votre premier test de paiement. Cependant, nous vous recommandons d’adapter la configuration à vos besoins.

7. [Configurer](La-Configuration) séparément l’extension pour chaque mode de paiement.

> _Si vous rencontrez un problème, vous devez éventuellement faire une mise à jour du Composer._
