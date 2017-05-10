# Additional WHERE conditions

* add additional filter using :where option

```
autocomplete :client, :name, { :where => 'region_id=1' }
```


it will select clients only from 'region_id=1'.
If user searches for text 'ab' in autocomplete field it will query the database:
```
SELECT  clients.id, clients.name FROM "clients" WHERE (LOWER(clients.name) LIKE 'ba%') AND (region_id=1) ORDER BY clients.name ASC LIMIT ?  [["LIMIT", 10]]
```