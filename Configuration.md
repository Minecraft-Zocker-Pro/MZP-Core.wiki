<h3>Configuration</h3>

<p>
After the Installation, the MZP-Core library create on the first startup the default structure files.<br>
There are three files.
<ul>
<li>Config</li>
<li>Storage</li>
<li>Message</li>
</ul>
</p>

<b>Config</b>

```
config:
  version: 0.0.2
  setup: true
core:
  server:
    name: my-server
```

<b>Storage</b>
```
config:
  version: 0.0.1
  setup: true
storage:
  database:
    mysql:
      enabled: false
      host: localhost
      port: 3306
      database: mzp_core
      username: mzp_core
      password: '!default'
    sql:
      enabled: true
  cache:
    redis:
      enabled: false
      host: localhost
      port: 3306
      database: mzp_core
      username: mzp_core
      password: '!default'
```

<p>
In the default setup is the SQLite already enabled. We prefer to use the MySQL database system for the maxium performance.<br>
In the next updates you can use the integrated redis cache system too.
</p>

<b>Message</b>
```
config:
  version: 0.0.1
  setup: true
message:
  prefix: '&6&l[MZP] '
  permission:
    deny: '&3You dont have permission!'
  command:
    permission:
      deny: '&3You dont have permission to execute this command!'
    sub:
      wrong: '&3Wrong sub command for this command!'
    arg:
      length: '&3Too many or to less arguments for this command!'
```

<p>
</p>