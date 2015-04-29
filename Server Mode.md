# Server Mode

> Configure Once, Backup Any Machine.

Setup root ssh access: http://unix.stackexchange.com/questions/92123/rsync-all-files-of-remote-machine-over-ssh-without-root-user

```
client_backup() {
  run on client
  cwd is /tmp/gutbackup
}
```

**Server**

```
$ pacaur -S gutbackup
```

**Client**

Install rsync

```
$ pacman -S rsync
```
