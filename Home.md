# Welcome to the thetrains wiki! 

## Useful links
* [Network Rail Data Feeds](https://datafeeds.networkrail.co.uk/ntrod/login)
* [Open Rail Data Wiki](https://wiki.openraildata.com//index.php?title=Main_Page)
* [Stomp.py documentation](http://jasonrbriggs.github.io/stomp.py/index.html)
* [NetworkX](https://networkx.github.io/)
* [Dash](https://dash.plotly.com/)

## Reference data links
* [SMART data](http://datafeeds.networkrail.co.uk/ntrod/SupportingFileAuthenticate?type=SMART)
* [CORPUS data](http://datafeeds.networkrail.co.uk/ntrod/SupportingFileAuthenticate?type=CORPUS)
* [TIPLOC location data](https://wiki.openraildata.com/index.php?title=File:TIPLOC_Eastings_and_Northings.xlsx.gz)

## Checking the mongodb database
```bash
mongo --username <MONGO_INITDB_ROOT_USERNAME> --password <MONGO_INITDB_ROOT_PASSWORD> --authenticationDatabase admin
use thetrains
db.BERTHS.find()  # To display all BERTH documents
```