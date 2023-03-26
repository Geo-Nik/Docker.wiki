# Install docker
* `sudo apt  install docker-compose`
* `docker build -t sunrise  --no-cache .` 
* `sudo docker-compose up --build`      - білдить з нуля усі імеджі
* `sudo docker-compose build`           - білдить тільки незбілджені імеджі
* `docker run -p 8000:8000 sunrise`
* `docker start django_container`     стартує тільки додаток
* `sudo docker-compose up`            стартує і додаток і базу даних