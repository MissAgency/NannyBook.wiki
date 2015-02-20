# Installation

`cd /var/www`

`mkdir MissAgency`

`sudo chown -R user:user MissAgency`

`cd MissAgency`

`git clone https://github.com/MissAgency/NannyBook.git`

`cd NannyBook`

`make  composer create-project symfony/framework-standard-edition`

`shopt -s dotglob && mv framework-standard-edition/* ./ && rm -Rf framework-standard-edition/`

`sudo chmod 775 ./ -R`

`sudo usermod -a -G <your user> www-data`

`setfacl -R -m u:www-data:rwX -m u:root:rwX app/cache app/logs`

`setfacl -dR -m u:www-data:rwX -m u:root:rwX app/cache app/logs`