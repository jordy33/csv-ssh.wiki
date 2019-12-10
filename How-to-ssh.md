IN the client machine execute

```
ssh-keygen -t rsa
```
It will create two files in the ~/.ssh directory
```
id_rsa
id_rsa.pub
```
Transfer the files to the server machine (substitute demo@198.51.100.00 with your server credentials)

```
cat ~/.ssh/id_rsa.pub | ssh demo@198.51.100.0 "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >>  ~/.ssh/authorized_keys"
```

