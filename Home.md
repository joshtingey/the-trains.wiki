# Welcome to the thetrains wiki! 

For now this just contains useful commands and examples I have found while working on this project.

## Checking the mongodb database

```bash
mongo --username <MONGO_INITDB_ROOT_USERNAME> --password <MONGO_INITDB_ROOT_PASSWORD> --authenticationDatabase admin
use thetrains
db.BERTHS.find()  # To display all BERTH documents
```

[SMART Data](http://datafeeds.networkrail.co.uk/ntrod/SupportingFileAuthenticate?type=SMART)
[CORPUS Data](http://datafeeds.networkrail.co.uk/ntrod/SupportingFileAuthenticate?type=CORPUS)