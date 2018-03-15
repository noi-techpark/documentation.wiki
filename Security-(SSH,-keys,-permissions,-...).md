SSH
===

Create a new `known_hosts` file out of a private or public key
--------------------------------------------------------------

- Get public key from private key: `ssh-keygen -yf id_rsa_sftp > my-public-key`
- Or, use the public key directly if it exists, for example `my-public-key`
- Create a `known_hosts` file: `touch known_hosts`
- Append a known host as IP or URL: `echo this-is-an-example.com >> known_hosts`
- Append the public key: `cat my-public-key >> known_hosts`
- If you use `HashKnownHosts yes` (Debian and Ubuntu does), you need to re-hash your `known_hosts`:
`ssh-keygen -Hf known_hosts`


Change private key's pass phrase
--------------------------------

`ssh-keygen -pf ~/.ssh/id_dsa`