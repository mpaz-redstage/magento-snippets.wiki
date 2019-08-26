## Compact, Extract, Sync files

### Sync files between two servers.
```bash
rsync -avz -e "ssh -p $portNumber" user@remoteip:/path/to/files/ /local/path/
```
### Compact files
```
tar --warning=no-file-changed --exclude='./generated' --exclude='./html-250219.tar.gz' --exclude='./shopgms' --exclude='./pub/media' --exclude='./homedir' --exclude='./shop_gms_m2.zip' --exclude='./shopgms.tar.gz' --exclude='./var' -czvf redstage_export.tar.gz .
```
