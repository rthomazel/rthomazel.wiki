# postgres

see also [psql](https://github.com/tcodes0/tcodes0/wiki/postgresql)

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