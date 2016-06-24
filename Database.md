# Database
Why couchDB ? Why not.

Some nice links :
* http://couchdb.pool-prime.net/xpm (global stats)
* http://couchdb.pool-prime.net/xpm/c270d681bacc11dfc3b112090d84f92e9da13ba8b363a2e9bfd9d1af7d569e06
  (works with block and trans hash)
* http://couchdb.pool-prime.net/xpm/_design/block/_view/by_height?limit=1&descending=true&include_docs=true
  (last block, works also with 'trans' in place of 'block')
* http://couchdb.pool-prime.net/xpm/_design/block/_view/by_height?key=123456&include_docs=true
* http://couchdb.pool-prime.net/xpm/_design/trans/_view/by_height?key=123456&include_docs=true
  (any block/trans by block heigt)
* http://couchdb.pool-prime.net/xpm/_design/xpm/_view/by_date?startkey=[2014,0]&endkey=[2015,1]&group=true&group_level=2
  (infos by month for 2014 year)

Data are the same as given by primecoind server (getblock & decoderawtransaction).
Stats by month http://couchdb.pool-prime.net/xpm/_design/xpm/_view/by_date?group=true&group_level=2
...