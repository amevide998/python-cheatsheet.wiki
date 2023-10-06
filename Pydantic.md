install : pip3 install pydantic

1. Creating Base Model 
```python
from pydantic import BaseModel


class User(BaseModel):
  id: int # example for type validation
  username: str
  email: str 
  status: str = 'active' # default value
```
