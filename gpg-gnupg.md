# pacman gpg keys handling

see https://stackoverflow.com/questions/5587513/how-to-export-private-secret-asc-key-to-decrypt-gpg-files

when installing packages, if running into gpg errors to import keys, check this: https://sks-keyservers.net/status look for a server that is green on HKPS column. then import key using that server `gpg --keyserver sks.pod02.fleetstreetops.com --recv-keys <pub key>`

*pubkey encrypt*
`gpg --sign --encrypt --armor file`
will output `file.asc` and ask for recipient email and keypassword
provide a gpg key you own

*pubkey decrypt*
gpg -d file.asc > out
provided you have the priv key of the reciepient used to sign the data!

*set key trust level*
`gpg --edit-key $EMAIL`
select key in prompt by typing a number (usually 1)
type `trust` to set trust level
quit

# correct .gnupg permissions

```bash
# To fix the " gpg: WARNING: unsafe permissions on homedir '/home/path/to/user/.gnupg' " error
# Make sure that the .gnupg directory and its contents is accessibile by your user.
chown -R $(whoami) ~/.gnupg/

# Also correct the permissions and access rights on the directory
chmod 600 ~/.gnupg/*
chmod 700 ~/.gnupg
```

# gpg priv key export

```bash
# use gpg --list-keys to find key id
# The ID is the second part of the second column
gpg --export-secret-keys --armor <key id> > secret.asc
# move secret asc to other machine
gpg --import secret.asc
gpg --edit-key <key id>
# see help
trust, 5, y quit
```

# gpg key rotate passphrase

```bash
gpg --edit-key <key-id>
passw
# provide old pw, new pw and confirmation
quit
```