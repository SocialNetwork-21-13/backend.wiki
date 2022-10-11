# User Models

## UserIn Model
- описывает данные, которые вводит пользователь
```python
class UserIn(BaseModel):
    name: str - Имя пользователя
    surname : str - Фамилия
    email: EmailStr - Почтовый адрес
    password: constr(min_length=8) - пароль
    password2: str - подтверждение
    username : str пароля
    gender : str - гендер)
    age : date - возраст
```
Далее `validator` проверяет, что введенные пароли совпадают

## User Model
- описывает данные пользователя, которые хранятся в самой базе данных
```python
class User(BaseModel):
    id: str = Field(default_factory=uuid.uuid4, alias="_id") - уникальный айдишник, который необходим, чтобы отличать одного пользователя от другого, можно задать вручную, однако `uuid.uuid4` генерит его самостоятельно
    profile_image: str = str(config["DEFAULT_IMAGE_ID"]) - содержит `file_id` по которому аватарку можно будет найти в базе данных, по умолчанию дается стандарное изображение, которое можно менять
    name: str - имя пользователя
    surname : str - фамилия
    email: EmailStr - почта
    hashed_password: str - хэшированный пароль, так как нельзя хранить обычный (это небезопасно)
    username: str - уникальное имя пользователя
    gender: str - гендер)
    age: date - возраст
    created_at: datetime.datetime - момент создания профиля (служебная информация, которая может пригодится)
    updated_at: datetime.datetime - момент обновления профиля (служебная информация, которая может пригодится)
```
Потом добавится какая-нибудь проверка на уникальность `username`