# linux importing pfx windows key files

```bash
IN=path/to/pfx
openssl pkcs12 -in "$IN" -legacy -nocerts -nodes -out out-filename.key
openssl pkcs12 -in "$IN" -legacy -clcerts -nokeys -out out-filename.cer
```

files will be in $PWD
store in `/etc/ssl`
cert and pem might be the same thing