# docker

Ce dépôt lance l'application Ouvretaferme sur votre machine, dans des conteneurs Docker : PHP-FPM, nginx, MySQL et Redis.

Il sert à tester l'application et à y contribuer, en local. Il n'est pas prévu pour la production.

## Installation

1. Installez Docker pour votre système : https://docs.docker.com/engine/install/

2. Clonez ce dépôt, puis le code source de l'application dans son dossier `src` :

   ```
   git clone https://github.com/ouvretaferme/docker-public.git otf
   cd otf
   git clone https://github.com/ouvretaferme/ouvretaferme-public.git src
   cp src/main/secret-example.c.php src/main/secret.c.php
   ```

3. Construisez et lancez les conteneurs :

   ```
   docker compose up --build -d
   ```

4. Importez la base de démonstration. Téléchargez https://media.ouvretaferme.org/demo.sql dans `docker/mysql/tmp/`, puis :

   ```
   docker exec -i mysql-otf sh -c 'mysql dev_ouvretaferme < /tmp/mysql/demo.sql'
   ```

5. Ajoutez à votre fichier `hosts` une ligne qui fait pointer `dev-ouvretaferme.org` et `www.dev-ouvretaferme.org` vers `127.0.0.1`.

6. Ouvrez http://www.dev-ouvretaferme.org dans votre navigateur.

## Au quotidien

- `docker compose up -d` relance les conteneurs, `docker compose up --build -d` les reconstruit après un changement du `Dockerfile`.
- Le dossier `src` est monté dans les conteneurs : une modification du code est servie sans reconstruction.
- Votre fichier `src/main/secret.c.php` reste sur votre machine, ne le remplacez pas en mettant le code à jour.
- Une commande PHP est lancée dans le conteneur, par exemple `docker exec -w /var/www/otf php-fpm-otf php framework/lime.php -e dev dev/test package=<package> file=<fichier>`.

## Ports

Tous les ports sont publiés sur `127.0.0.1` seulement : l'application sur 80, MySQL sur 3316, Redis sur 6389.

Le port 80 doit être libre sur votre machine.

## Suppression

Depuis le dossier `otf` :

- `docker compose down` arrête et supprime les conteneurs.
- `docker compose down -v` supprime aussi les volumes, donc la base de données.

## Licence

Copyright (C) 2024-2026 SAS OTF et les contributeurs de Ouvretaferme.

Ce dépôt est un logiciel libre : vous pouvez le redistribuer et le modifier selon les termes de la licence publique générale GNU Affero publiée par la Free Software Foundation, version 3 ou, à votre choix, toute version ultérieure. Il est distribué sans aucune garantie ; voir le fichier `LICENSE`.
