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