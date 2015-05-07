Most of the time, the remote host may not be alive, the solution is run the backup every hour with a duration at least 24 hours from the last time backuped.

Download [run-once script](https://github.com/gutenye/gututils/blob/master/run-once) and put it into `/usr/bin/`

```
# systemctl edit gutbackup@.service

  [Service]
  ExecStart=/usr/bin/run-once %i 24 /usr/bin/gutbackup backup %i

# systemctl edit gutbackup@.timer

  [Timer]
  OnCalendar=hourly
```
