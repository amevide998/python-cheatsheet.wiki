install : pip3 install pydantic

1. Creating Base Model 
```python
from pydantic import BaseModel
from typing import Optional


class User(BaseModel):
  id: int # example for type validation
  username: str
  email: str 
  status: str = 'active' # default value
  address: Optional[str] # Optional value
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

3. Validator 
```python
from pydantic import BaseModel, field_validator
from enum import Enum

class User(BaseModel):
    name: str
    age: int

    @field_validator("age")
    def validate_age(cls, age):
        if age < 18:
            raise ValueError("age must be 18 or above")
        return age

# instance will raise error if age is under 18
```