# Install python library
```bash
pip3 install SQLAlchemy
```

# Model configuration

## User role implementation

```python
#!/usr/bin/python3
from sqlalchemy import JSON
# ...
class User:
    # ...
    roles = Column(JSON, default=['ROLE_USER'])
```

# Tips

## Select a specific column

```python
#!/usr/bin/python3
import Table1
#...
query = session.query(Table1).with_entities(Table1.columnName)
#...
```

## Jointure

*Case*:

```python
#!/usr/bin/python3
import Table1
import Table2
#...
query = session.query(Table1).join(Table2)
#...
```

## Select a specific table

*Case*:

```python
#!/usr/bin/python3
import Table1
import Table2
#...
query = session.query(Table1).join(Table2.linkedAttributeToTable1).with_entities(Table2)
#...
```

## Subquery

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