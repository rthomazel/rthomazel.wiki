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

```postgresql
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