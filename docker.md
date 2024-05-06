Sql and psql with docker

connect to posgress using psql inside docker
`sudo docker-compose exec postgres psql -U postgres -d hub`

describe table
`\d table`

connect to db
`\c` 

quit
`\q`

list all tables
`\dt`

listall dbs
`\l`

delete row
`DELETE FROM table_name WHERE condition;`

clone db
Name of new database which we have cloning from another database
`create database <name> WITH TEMPLATE old_database_name`

kill off containers and volumes using docker-compose
`docker-compose down --rmi all -v`

if fail, you may need to `docker ps -a` and remove any images that errored with `docker rm <image id>`

dump docker dp to local file
`sudo docker-compose exec postgres pg_dump -h localhost -U "postgres" "hub" --format plain > "hub.dump.sql"`
to restore
`psql -d hub -f hub.dump.sql`

## docker generic commands

#### cp

use `docker cp 5810d91ee2e5:/out.txt $PWD/out.txt`
where
`5810d91ee2e5` is container id from `docker ps`

#### shell

`docker exec -it <container id> bash`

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