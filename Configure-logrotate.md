To rotate the log files (production and search logs) and avoid them becoming really huge we recommend using logrotate.
To configure it you have to do the following commands:

```bash
cp /u/apps/vish/current/lib/scripts/restart_sphinx.sh /u/apps/vish/shared/scripts/.
chmod +x /u/apps/vish/shared/scripts/restart_sphinx.sh
```

Now edit a file called /etc/logrotate.d/vish with the content of the file located in your vish installation at the path /extras/logrotate.conf changing the word username for your real Ubuntu username.