# psql

```bash
psql -U postgres -d db-name-here
\dt # to list definitions

psql -U your@company.com -d hub -h path/to/your/socket/directory/not/socket/itself
# -U user
# -d dbname
# -h host/socket

# column information
SELECT column_name, is_nullable, data_type, column_default FROM information_schema.columns WHERE table_name = 'foo';
```

## output column as binary

```bash
# psql: \o file.out
# 'to file 'out.txt'' requires special pg permissions and may fail, 'to stdout' is more lax
copy (select yourcol from table where value = 'tacos') to stdout (format binary);
\o
\q
cat file.out
```