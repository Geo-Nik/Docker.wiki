# Install docker
* `sudo apt  install docker-compose`
* `docker build -t sunrise  --no-cache .` 
* `sudo docker-compose up --build`      - білдить з нуля усі імеджі
* `sudo docker-compose build`           - білдить тільки незбілджені імеджі
* `docker run -p 8000:8000 sunrise`
* `docker start django_container`     стартує тільки додаток
* `sudo docker-compose up`            стартує і додаток і базу даних

# Ubuntu commands: docker
## Kill a connection:
* `sudo ss -lptn 'sport = :5432'`
* `sudo kill <pid>`

## Inspect the container
* `sudo docker ps`
* `docker inspect CONTAINER_ID | grep "IPAddress"`
* `docker inspect CONTAINER_ID | grep -i "IPaDDreSS"`

# Copy files from docker to local and back
* `sudo docker cp sunrise_db_1:/var/lib/postgresql/gis_wgs.gz /home/vnikulishyn/test/gis_wgs.gz`
* `sudo docker cp /home/vnikulishyn/test/gis_wgs.gz sunrise_db_1:/var/lib/postgresql/gis_wgs.gz`
* `sudo docker cp /home/vnikulishyn/test/data sunrise_db_1:/var/lib/postgresql/data`

# Fast commands
* `sudo docker start sunrise_db_1`
* `sudo docker exec -it f9987e59b1cb bash`