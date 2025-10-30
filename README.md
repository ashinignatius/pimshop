# Demo and Blue Print Application for Pimcore

This demo package is intended to be used by Pimcore newcomers who want to learn Pimcore and see it in action. 
It's tailored get an overview of Pimcores CMS, DAM, PIM and E-Commerce functionality and can be used as a blue print for 
E-Commerce Applications built with Pimcore. If you are an experienced Pimcore developer, have a look at the Skeleton linked below instead.

## Getting started 
```bash
COMPOSER_MEMORY_LIMIT=-1 composer create-project --no-scripts pimcore/demo my-project
cd ./my-project
./bin/console assets:install --symlink --relative
./vendor/bin/pimcore-install
./bin/console cache:clear
```

- Point your virtual host to `my-project/public`
- [Only for Apache] Create `my-project/public/.htaccess` according to https://pimcore.com/docs/platform/Pimcore/Installation_and_Upgrade/System_Setup_and_Hosting/Apache_Configuration/ 
- Open https://your-host/admin in your browser
- Done! 😎


## Docker

You can also use Docker to setup a new Pimcore Installation.
You don't need to have a PHP environment with composer installed.

### Prerequisits

* Your user must be allowed to run docker commands (directly or via sudo).
* You must have docker-compose installed.
* Your user must be allowed to change file permissions (directly or via sudo).

### Follow these steps

1. Initialize the demo project using the `pimcore/pimcore` image
    ``docker run -u `id -u`:`id -g` --rm -v `pwd`:/var/www/html pimcore/pimcore:php8.3-latest composer create-project --no-scripts pimcore/demo my-project``
1. Go to your new project
    `cd my-project/`
1. Part of the new project is a docker compose file
    * Run `` echo `id -u`:`id -g` `` to retrieve your local user and group id
    * Open the `docker-compose.yaml` file in an editor, uncomment all the `user: '1000:1000'` lines and update the ids if necessary
    * Start the needed services with `docker compose up -d`
    * Install the assets by running the script `docker compose exec php bin/console assets:install --symlink --relative`
1. Install pimcore and initialize the DB
    `docker compose exec php vendor/bin/pimcore-install --mysql-host-socket=db --mysql-username=pimcore --mysql-password=pimcore --mysql-database=pimcore`
    * When asked for admin user and password: Choose freely
    * This can take a while, up to 20 minutes
1. Clear and warm up the cache with `docker compose exec php bin/console cache:clear`
1. :heavy_check_mark: DONE - You can now visit your pimcore-demo:
    * The frontend: <http://localhost>
    * The admin interface, using the credentials you have chosen above:
      <http://localhost/admin>

## Pimcore Platform Version
By default, Pimcore Platform Version is added as a dependency which ensures installation of compatible and in combination 
with each other tested versions of additional Pimcore modules. More information about the Platform Version can be found in the 
[Platform Version docs](https://github.com/pimcore/platform-version). 

It might be necessary to update a specific Pimcore module to a version that is not included in the Platform Version.
In that case, you need to remove the `platform-version` dependency from your `composer.json` and update the module to
the desired version.
Be aware that this might lead to a theoretically compatible but untested combination of Pimcore modules.

## Setting Up This Project from Scratch (Mac/Linux)

If you're cloning this project repository and need to set it up:

### Prerequisites
* Docker Desktop installed (or Docker Engine + Docker Compose)
* Git

### Steps

1. **Clone the repository:**
   ```bash
   git clone <repository-url> pimshop
   cd pimshop
   ```

2. **Get your user and group IDs:**
   ```bash
   echo $(id -u):$(id -g)
   ```
   Note these numbers (e.g., `501:20`)

3. **Configure Docker Compose for your user:**
   - Open `docker-compose.yml` in an editor
   - Find the line: `# user: "${UID:-1000}:${GID:-1000}"  # Commented out for Windows compatibility - uncomment on Linux/Mac`
   - Uncomment and update it with your actual IDs:
     ```yaml
     user: "501:20"  # Replace with your UID:GID from step 2
     ```

4. **Start the Docker services:**
   ```bash
   docker compose up -d
   ```
   This starts:
   - PHP 8.2 container (Pimcore)
   - Nginx web server (port 80)
   - MariaDB database (port 3306)

5. **Wait for database to initialize** (10-15 seconds):
   ```bash
   docker compose logs -f db
   ```
   Press Ctrl+C when you see "ready for connections"

6. **Install assets:**
   ```bash
   docker compose exec php bin/console assets:install --symlink --relative
   ```

7. **Install Pimcore and initialize database:**
   ```bash
   docker compose exec php vendor/bin/pimcore-install \
     --mysql-host-socket=db \
     --mysql-username=pimcore \
     --mysql-password=pimcore \
     --mysql-database=pimcore
   ```
   - When prompted, set up admin user email and password
   - This may take 10-20 minutes

8. **Create cache directories and set permissions:**
   ```bash
   docker compose exec php mkdir -p var/cache/dev var/cache/prod var/log public/var
   docker compose exec php chmod -R 777 var public/var
   ```

9. **Clear the cache:**
   ```bash
   docker compose exec php bin/console cache:clear
   ```

10. **Access your Pimcore instance:**
    - **Frontend**: http://localhost
    - **Admin**: http://localhost/admin (use credentials from step 7)

### Troubleshooting

**Permission errors?** Make sure step 3 is completed correctly with your actual user/group IDs.

**Database connection errors?** Wait longer after step 4, or check database logs:
```bash
docker compose logs db
```

**Cache directory errors (e.g., "Unable to create the cache directory")?** 
Create the directories and set proper permissions:
```bash
docker compose exec php mkdir -p var/cache/dev var/cache/prod var/log public/var
docker compose exec php chmod -R 777 var public/var
docker compose exec php bin/console cache:clear
```
Then refresh your browser.

## Other demo/skeleton packages
- [Pimcore Skeleton](https://github.com/pimcore/skeleton/)
