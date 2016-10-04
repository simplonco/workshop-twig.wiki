## Créer un dossier de projet

```sudo mkdir workshop_twig```

## Cloner le repo


```cd workshop_twig```

```git init```

```git clone https://github.com/simplonco/php-workshop-twig.git```

## Installation du projet

```php bin/composer install```

> Il se peut qu'un erreur surgisse à la fin de l'installation, cette erreur est liée au cache, vous devez disposer des droits d'écriture dans /var/cache ;)

Installation de toutes les dépendances de Symfony pour le projet et le paquet fixtures (déjà présent dans le composer.json et dans le kernel)

Lien vers la doc fixtures (permet de générer des données dans votre base de donnée déjà présentes dans le projet : https://packagist.org/packages/doctrine/doctrine-fixtures-bundle
## Créer une base de donnée vierge sur PhpMyAdmin (votre local)

Accèder à votre instance de PhpMyAdmin et créez une nouvelle base de données.
## Créer la structure de votre base de donnée depuis Doctrine

Nous allons modifier notre fichier parameters.yml pour y indiquer vos identifiants d'accès à votre base de donnée locale. Ensuite nous allons créer le schema de notre Entité dans la base de donnée avec la commande suivante

`php bin/console doctrine:schema:update --force`

## Insérer les données présentes

Les données existent déjà dans le projet, elles sont stockés dans `'src/DataFixtures/ORM/LoadSimplon.php'`. Grâce à la commande suivante nous allons utiliser fixtures pour insérer ces données.

`php bin/console doctrine:fixtures:load`
![](http://i.imgur.com/z86VoBM.png)

## Comment le lancer le serveur Symfony ?

`php bin/console server:run`

Penser à bien lancer votre serveur pour voir le résultat dans votre navigateur

Vous êtes à présent prêt pour démarrer 💃


> Merci à Justin Baroux, ancien apprenant Simplon Boulogne S/mer pour ce workshop.
