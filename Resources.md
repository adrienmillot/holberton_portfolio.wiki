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

### Jointure

# Flask

## Install Flask

```bash
pip3 install flask
```

# JQuery

# Flutter