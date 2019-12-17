```
<If "%{REMOTE_ADDR} != '191.179.236.208' && %{REMOTE_ADDR} != '64.124.162.198'">
# Browser Authentication
AuthType Basic
AuthName "Protected Area"
AuthUserFile /home/ad0b05fa/dev.shopgms.com/html/.htpasswd
Require valid-user
</If>
```