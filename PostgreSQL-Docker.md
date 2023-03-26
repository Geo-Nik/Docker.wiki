# Run postgres in Docker

* `sudo docker exec -it 21b39807e3aa bash`
* `su - postgres`
* `pg_dump gis_wgs | gzip > gis_wgs.gz`
* `psql`

#Restore from dump
* `sudo docker exec -it 21b39807e3aa bash`
* `su - postgres`
* `pg_restore -d gis_wgs /var/lib/postgresql/gis_wgs.gz`

* `psql -f /var/lib/postgresql/data/data gis_wgs`