# ssh key passw automation using expect

```bash
#!/usr/bin/expect -f
spawn ssh-add /home/user/.ssh/id_rsa
expect "Enter passphrase for /home/user/.ssh/id_rsa:"
send "passphrase\n";
expect "Identity added: /home/user/.ssh/id_rsa (/home/user/.ssh/id_rsa)"
interact
```
[link](https://unix.stackexchange.com/questions/90853/how-can-i-run-ssh-add-automatically-without-a-password-prompt)

# change ssh key password

```bash
ssh-keygen -f ~/.ssh/id_rsa -p
```

## calculate ssh key fingerprint
- cat public key, remove leading strings, copy base64payload
- echo -n $base64payload | base64 -D | md5

# rsync over ssh using tailscale

```bash
# use tailscale status to see host name, ip not needed
rsync -avz README.md root@<host>:/root
```