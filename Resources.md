# Python

## Install python

```bash
sudo apt-get install python3
```

## Install pip

```bash
sudo apt-get install python3-pip
```

# MySQL

## Install MySQL

```bash
sudo apt-get install mysql-server
```

## Install python library

```bash
sudo apt-get install python3-dev
sudo apt-get install libmysqlclient-dev
sudo apt-get install zlib1g-dev
pip3 install mysqlclient
```

# SQLAlchemy

## Install python library
```bash
pip3 install SQLAlchemy
```

## Model configuration

### User role implementation

```python
#!/usr/bin/python3
from sqlalchemy import JSON
# ...
class User:
    # ...
    roles = Column(JSON, default=['ROLE_USER'])
```

## Tips

### Select a specific column

```python
#!/usr/bin/python3
import Table1
#...
query = session.query(Table1).with_entities(Table1.columnName)
#...
```

### Jointure

*Case*:

```python
#!/usr/bin/python3
import Table1
import Table2
#...
query = session.query(Table1).join(Table2)
#...
```

### Select a specific table

*Case*:

```python
#!/usr/bin/python3
import Table1
import Table2
#...
query = session.query(Table1).join(Table2.linkedAttributeToTable1).with_entities(Table2)
#...
```

### Subquery

*Case*:

```python
#!/usr/bin/python3
import Table1
import Table2
#...
subquery = session.query(Table1).join(Table2).subquery()
query = session.query(Table3).filter(subquery)
#...
```

# Flask

## Install Flask

```bash
pip3 install flask
```

# JQuery

# Flutter