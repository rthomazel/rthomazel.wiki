# postgres

**PostgreSQL UTC Timezone Quirk**

`TIMESTAMP WITHOUT TIME ZONE` columns (the default in Postgres) carry no timezone info. Applying `AT TIME ZONE 'America/New_York'` to one of these tells Postgres to *interpret* the value as already being in that timezone, and the result is a `TIMESTAMP WITH TIME ZONE` — which Postgres displays in UTC.

To properly convert a UTC-stored timestamp to a target timezone, use two `AT TIME ZONE` steps:

```sql
(time_start AT TIME ZONE 'UTC') AT TIME ZONE 'America/New_York'
```

1. First `AT TIME ZONE 'UTC'` — labels the value as UTC, producing a `TIMESTAMP WITH TIME ZONE`.
2. Second `AT TIME ZONE 'America/New_York'` — converts it to the target timezone, returning a `TIMESTAMP WITHOUT TIME ZONE` in local time.

## seq error fix

```sql
SELECT MAX(the_primary_key) FROM the_table;   
SELECT nextval('the_primary_key_sequence');
-- nextval needs to be hight than the table
SELECT setval('the_primary_key_sequence', (SELECT MAX(the_primary_key) FROM the_table)+1);
-- just getting the value fixes, or set it with setval
```

## drop all tables quickly

```sql
DROP SCHEMA public CASCADE;
CREATE SCHEMA public;
     
GRANT ALL ON SCHEMA public TO postgres;
GRANT ALL ON SCHEMA public TO public;
```

# [postgres upgrade](https://wiki.archlinux.org/title/PostgreSQL#Upgrading_PostgreSQL)

``` bash
systemctl stop postgresql
sudo -i
mv /var/lib/postgres/data /var/lib/postgres/olddata
mkdir /var/lib/postgres/data /var/lib/postgres/tmp
chown postgres:postgres /var/lib/postgres/data /var/lib/postgres/tmp
exit
sudo -iu postgres
cd /var/lib/postgres/tmp
initdb -D /var/lib/postgres/data --encoding=UTF8
# it is the old version upgrading from, ls /opt might reveal it
pg_upgrade -b /opt/pgsql-14/bin -B /usr/bin -d /var/lib/postgres/olddata -D /var/lib/postgres/data
exit
systemctl start postgresql
# 6 is number of cores
sudo -u postgres vacuumdb --all --analyze-in-stages --jobs=6
echo echoing cleanup commands
echo sudo -i
echo rm -fr /var/lib/postgres/olddata
echo rm -fr /var/lib/postgres/tmp
echo exit
```
---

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

## update binary column

```bash
# psql ...
\lo_import '/cygdrive/c/Users/Chloe/Downloads/Contract.pdf' # relative path also works
# lo_import 921628
update contracts set contract = lo_get(921628) where id = 77;
```

as superuser function `pg_read_binary_file` could be used

## select inside loop

```sql
do $$
declare
	-- notice the semicolons;
	ids text[] := array['aa05ad2b-d807-4dc8-8af9-b0c77668ea81', '9aa4c846-88a4-4e77-96d7-ea718118436c'];
	the_id text;
	out_count int;
	
	begin foreach the_id in array ids loop
		-- select into necessary
		select count(m.id) into out_count from members m where payer_config_id = the_id::uuid;
		-- query has no output, use raise notice
		RAISE NOTICE 'id: %, count: %', the_id, out_count; 
	end loop;
end $$;
```

# grant RO access to your user
```
GRANT USAGE ON SCHEMA public TO "you@email.com";

GRANT SELECT
ON ALL TABLES IN SCHEMA public
TO "you@email.com";

ALTER DEFAULT PRIVILEGES IN SCHEMA public
GRANT SELECT ON TABLES
TO "you@email.com";
```

# grant RW access but not admin (no truncate etc) to your user
```
GRANT USAGE, CREATE ON SCHEMA public TO "you@email.com";

-- Read/write access to existing tables
GRANT SELECT, INSERT, UPDATE, DELETE
ON ALL TABLES IN SCHEMA public
TO "you@email.com";

ALTER DEFAULT PRIVILEGES IN SCHEMA public
GRANT SELECT, INSERT, UPDATE, DELETE
ON TABLES TO "you@email.com";

ALTER DEFAULT PRIVILEGES IN SCHEMA public
GRANT USAGE, SELECT
ON SEQUENCES TO "you@email.com";

-- Sequence access (SERIAL / auto-increment columns)
GRANT USAGE, SELECT
ON ALL SEQUENCES IN SCHEMA public
TO "you@email.com";

```