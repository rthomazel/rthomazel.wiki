# psql

`psql -U postgres -d db-name-here`
`\dt` to list definitions

`psql -U hub-server -W -d hub -h /home/vacation/eleanor_sql_sockets/ele-qa-436057:us-east1:eleanor-postgres`
-U user
-W prompt pass
-d dbname
-h host/socket

column information
`SELECT column_name, is_nullable, data_type, column_default FROM information_schema.columns WHERE table_name = 'foo';`
