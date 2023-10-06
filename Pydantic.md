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
2. Enum 
```python
from pydantic import BaseModel
from enum import Enum


class Role(Enum):
    PREMIUM = "premium"
    BASIC = "basic"


class User(BaseModel):
    name: str
    age: int
    role: Role


user = User(
    name="vide",
    age=25,
    role=Role.BASIC
)

```