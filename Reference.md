### Options

```
from="/"
to="/backup"
conf="$to/conf"
backup_options="--archive --hard-links --acls --xattrs --compress --verbose --human-readable -P --stats --del --delete-excluded --recursive --super"
restore_options="--archive --hard-links --acls --xattrs --compress --verbose --human-readable -P --stats"
check_root=false
```

### Normal Mode

```
backup() {
  cwd is /backup/<profile>/work
}

```
