# Versions

Les versions de ce niveau. [tests/Docs/DocsConsistencyTest.php](../tests/Docs/DocsConsistencyTest.php) compare ce document à [composer.lock](../composer.lock), [composer.json](../composer.json) et au [Dockerfile](../Dockerfile) : le test échoue si une version ne correspond plus.

Pour lire une contrainte comme `8.2.*`, voir [la fiche sur Composer](https://github.com/baptistedev-fullstack/symfony-debutant-nv1/blob/main/docs/formations/02-composer-et-flex.md).

## Socle

| Élément | Version | Rôle |
|---|---|---|
| PHP | 8.5.14 | Le langage. Version de l'image Docker. `composer.json` exige `>=8.5.12` : la 8.5.11 a des failles activement exploitées |
| Symfony | `8.2.*` | Le framework. Tous les paquets Symfony sont limités à cette branche |
| FrankenPHP | 1.14.3 | Le serveur web et PHP, voir [docker.md](docker.md) |

L'image Docker `dunglas/frankenphp:1.14.3-php8.5.14-trixie` repose sur Debian 13, dite `trixie`, et embarque Caddy 2.11.9.

La CI demande PHP `8.5` : elle reçoit la dernière version disponible de cette branche, qui doit rester au moins égale à 8.5.12.

Les paquets Symfony n'ont pas tous le même numéro de correctif, par exemple `symfony/runtime` et `symfony/console` ci-dessous. C'est normal : un composant sans changement ne reçoit pas de nouvelle version. La commande `php bin/console about` donne la version du framework.

Ce niveau n'ajoute aucun paquet à ceux de Debutant-Nv1 : services, conteneur et attributs `#[Autowire]` viennent déjà avec `symfony/framework-bundle`.

**Un paquet du système n'a pas de version figée : `linux-libc-dev`.** Il vient de l'image de base et contient des fichiers du noyau Linux, utiles à la compilation. Des failles y ont été corrigées après la construction de cette image. Le `Dockerfile` installe donc la version la plus récente, celle du jour de la construction. La ligne est à retirer quand une image de base plus récente contient la correction.

## Paquets de production (`require`)

| Paquet | Version | Rôle |
|---|---|---|
| `symfony/asset` | v8.2.3 | La fonction `asset()`, qui donne l'URL de la feuille de style |
| `symfony/console` | v8.2.3 | Les commandes `bin/console` |
| `symfony/dotenv` | v8.2.3 | La lecture des fichiers `.env` |
| `symfony/flex` | v2.12.0 | Le plugin Composer qui applique les recettes |
| `symfony/framework-bundle` | v8.2.3 | Le cœur de Symfony : Kernel, contrôleurs, configuration |
| `symfony/runtime` | v8.2.1 | Le démarrage de l'application depuis `public/index.php` |
| `symfony/twig-bundle` | v8.2.3 | L'intégration de Twig |
| `symfony/yaml` | v8.2.3 | La lecture des fichiers YAML et `lint:yaml` |

`composer.json` exige aussi deux extensions de PHP, `ext-ctype` et `ext-iconv`, présentes dans l'image Docker.

## Paquets de développement (`require-dev`)

| Paquet | Version | Rôle |
|---|---|---|
| `phpunit/phpunit` | 13.5.7 | Le lancement des tests |
| `symfony/browser-kit` | v8.2.3 | Le navigateur simulé des tests fonctionnels |
| `symfony/css-selector` | v8.2.3 | Les sélecteurs CSS dans les assertions |
| `symfony/maker-bundle` | 1.68.0 | Les commandes `make:*` qui génèrent du code |

## Dépendances indirectes

Les paquets ci-dessus en installent d'autres, comme `symfony/routing`, `symfony/http-kernel` ou `twig/twig`. Ils sont tous dans [composer.lock](../composer.lock), mais ce projet ne choisit directement que les paquets listés plus haut.

```bash
composer show --direct
composer show --tree
```

La première commande liste les paquets directs et leur version installée, la seconde montre qui dépend de quoi.

## Durée de vie

Le parcours suit la version stable du moment, aujourd'hui Symfony 8.2. La commande `php bin/console about` indique sa fin de maintenance, en juillet 2027 : ce n'est pas une version à support long. Ce projet passera donc à la 8.3, prévue en mai 2027, puis à la 8.4 LTS, prévue en novembre 2027.

### De la 8.1 à la 8.2

Ce projet a été créé avec Symfony 8.1, puis mis à jour. [La fiche sur Composer](https://github.com/baptistedev-fullstack/symfony-debutant-nv1/blob/main/docs/formations/02-composer-et-flex.md#mettre-à-jour-symfony) décrit les commandes. Ce que la mise à jour a changé ici :

| Changement | Pourquoi |
|---|---|
| `router:` et `cache:` remplacent `framework.router:` et `framework.cache:` | En 8.2, chaque composant a son propre bundle et sa propre clé. Les anciennes clés marchent encore |
| `when@prod` a disparu de `routing.yaml` | `strict_requirements` prend maintenant la bonne valeur tout seul selon le mode debug |
| `session.isolate_attributes: true` | Modifier un objet lu en session sans rappeler `set()` n'a plus d'effet caché |
| `storage_factory_id` a disparu de `when@test` | La session simulée est devenue la valeur par défaut des tests |
| `config/schema.json` et l'en-tête `yaml-language-server` | L'autocomplétion de la configuration dans l'éditeur |
