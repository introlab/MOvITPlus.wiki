# MongoDB backup 

```bash
# This will create a dump/MovIt directory with all documents.
mongodump --db MovIt

# This will create an archive of the dump
tar cvzf movit_db_backup.tar.gz dump
```


