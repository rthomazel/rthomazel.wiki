Sql and psql with docker

connect to posgress using psql inside docker
`sudo docker-compose exec postgres psql -U postgres -d hub`

describe table
\d table

connect to db
\c 

quit
\q

list all tables
\dt

list all dbs
\l

delete row
`DELETE FROM table_name WHERE condition;`

clone db
create database new_database_name (Name of new database which we have cloning from another database) WITH TEMPLATE old_database_name

kill off containers and volumes using docker-compose
`docker-compose down --rmi all -v`

if fail, you may need to `docker ps -a` and remove any images that errored with `docker rm <image id>`

dump docker dp to local file
`sudo docker-compose exec postgres pg_dump -h localhost -U "postgres" "hub" --format plain > "hub.dump.sql"`
to restore
`psql -d hub -f hub.dump.sql`

## docker cp from container to local fs

use `sudo docker cp 5810d91ee2e5:/out.txt $PWD/out.txt`
where
postgres is the container for docker-compose, and 5810d91ee2e5 is the container for docker
`5810d91ee2e5` is from `sudo docker ps`
`/out.txt` is from `sudo docker-compose exec postgres pwd` which replies with `/` and `out.txt` is the file I want. `exec postgres ls` also works btw!

### docker nuke
```bash
removecontainers() {
    docker stop $(docker ps -aq)
    docker rm $(docker ps -aq)
}

armageddon() {
    removecontainers
    docker network prune -f
    docker rmi -f $(docker images --filter dangling=true -qa)
    docker volume rm $(docker volume ls --filter dangling=true -q)
    docker rmi -f $(docker images -qa)
}
```