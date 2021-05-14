# MongoDB backup 

```bash
# This will create a dump/MovIt directory with all documents.
mongodump --db MovIt
# This will create an archive of the dump
tar cvzf movit_db_backup.tar.gz dump
```

# MongoDB restore
```bash
# Extract the archive (will create the dump directory)
tar xvzf movit_db_backup.tar.gz
# Make sure backend if disabled when updating (it is using the database)
sudo systemctl stop movit_backend.service
# Drop current content of database
mongo MovIt --eval "db.dropDatabase();"
# Restore the DB (from the dump directory)
mongorestore
# Re-Start backend
sudo systemctl start movit_backend.service 
```

# MongoDB (Re) Install from scratch
```bash
# Remove MongoDB from system
sudo apt-get remove mongodb
# Cleanup database files 
sudo rm -rf /var/lib/mongodb
# Re-Install MongoDB
sudo apt-get install mongodb
# Enable MongoDB
sudo systemctl enable mongodb
# Start MongoDB
sudo systemctl start mongodb
# Init MOvIT database
cd ~/MOvITPlus/MOvIT-Detect-Backend/
sudo node initDatabase.js
```


