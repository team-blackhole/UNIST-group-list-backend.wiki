### class BaseModel()                         # 기본 model, 이것을 상속할 예정이다.
```python
created_at = models.DateTimeField(auto_now_add=True)  # 생성 TimeStamp
updated_at = models.DateTimeField(auto_now=True)      # 변경 TimeStamp
```
---

### class User()
```python
id
password
email                                   # UNIST 인증용 이메일
is_admin
is_active                               # 유저 활성화 상태
ClubController                          # ManyToMany
```

### class ClubController()
```python
# Club과 User를 연결해준다
User                                    # ManyToMany
Club                                    # ManyToMany
permission
```

### class Club()
```python
club_name
introduce
background_image
thumbnail_image
posting                                 # ManyToMany
tag                                     # ManyToMany
```

### class Post() 
```python
title
contents
schedule
place
thumbnail_image
is_active
is_public
```

### class Notice()
```python
title
contents
event_date
is_active
is_public
```

### class Tag() 
```python
tag_name
```
