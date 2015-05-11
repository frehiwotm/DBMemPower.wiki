Arguments

- number of rows to import (argparse)
- type of query


TODO
- check memory-reading behavior of csv.reader
- split into functions or modules


``` python

tableSpec = {'nation.csv':{'table': 'NATION',
                               'cols':['N_NATIONKEY', 'N_NAME', 'N_REGIONKEY', 'N_COMMENT']
                               }
                 
                 
                 
                 
                 }
    handler = self.tableSpec[fileName]
            count = 0
            for row in inputReader:
                
                executeInsert(c, handler['table'], handler['cols'], row)
    
```