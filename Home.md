#### [Prerequisites]

[Docker](https://docs.docker.com/engine/install/)

[Docker compose](https://docs.docker.com/compose/install/)

For GPU support: [NVIDIA Container Toolkit (linux)](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html) or [NVIDIA Container Toolkit (WSL2)](https://docs.nvidia.com/cuda/wsl-user-guide/index.html)

#### [Local installation]

 1. On your host make a folder and give it a name to your liking.
 2. Select the development branch on this repository.
 3. Navigate to /src/web-app/ and download the folder container_conf.\

![chrome_fscWbBRAUB](https://user-images.githubusercontent.com/113676153/207002915-2dc3ee13-6972-4f5f-9df2-9b89a4e3951f.png)

 4. Navigate to /src/ and download the files .env.example and docker-compose.yml. These two files are specifically made for a local installation.
 5. Put the downloaded container_conf directory and the files .env.example and compose.yml inside your created folder. \
    Your directory structure should look something like this: \
 
![dir_tree](https://user-images.githubusercontent.com/113676153/207003286-b26065e5-e9eb-488d-a0df-b6da5fbf9b18.svg)

 6. Rename your .env.example to .env
 7. Open the .env file with a text editor of your liking.
 8. Write the location to your grid cell folder in the `EXTERNAL_DIRECTORY` variable. For example `EXTERNAL_DIRECTORY=/mnt/d/fotos/LR/`. The directory you specify should at least contain the directory “grid_500m”: \

![dir_fotos](https://user-images.githubusercontent.com/113676153/207003388-355d8bf5-cd69-4522-8d0b-96859d8daa7e.svg)

 9. Also, configure the variables `ENV_LOCATION`, `PHP_CONF_LOCATION` and `NGINX_CONF_LOCATION`, the examples listed in the .env file work with the setup described here.
10. When GPUs are used, it is possible to define the amount of GPUs or the GPU id's. So in the .env file one of the two variables has to be removed, for example, `\[GPU_IDS/GPU_AMOUNT\]=` will be `GPU_IDS=`.
    1. If no GPUs are used altogether the variable `\[GPU_IDS/GPU_AMOUNT\]=` can be removed completely
11. It is recommended to change the “DB_USERNAME” and “DB_PASSWORD” to something stronger. NOTE: changing any of the Database variables after the database has been created will not work. You will either have to delete the database volume or change the username and password manually.
12. Save the .env file when you are done.
13. Change the owner and group of the container_conf directory and .env file to www-data: \

![chown](https://user-images.githubusercontent.com/113676153/207003467-c0cc5118-6e31-4d2f-bd8d-e3c0406b011a.svg)

14. You can now start the application with `docker compose up -d`
15. Now we will have to seed the database this is accomplished by running the command: \
    `docker exec web-app php artisan migrate:fresh --seed --force`
16. When the seeding is done you can generate an app key and after that cache parts of the application: \

![config](https://user-images.githubusercontent.com/113676153/207003531-a1339db8-8ffc-48a8-ae59-8ce0bc4433b5.svg)

17. If everything is done correctly you can now access the website with [localhost](http://localhost)