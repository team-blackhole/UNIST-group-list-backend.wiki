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
username                                   # UNIST 인증용 이메일
permissions                            # ForeignKey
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
id
name
introduce_one_line                      # 소모임 한 줄 소개
introduce_all                           # 소모임 소개
thumbnail_image
is_show                                 # 페이지 노출 여부
manager                                 # ManyToMany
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
title                          # 제목
contents                       # 내용
is_shown                       # 공개 여부
is_public                      # If false, it's only for members
```

### class Tag() 
```python
tag_name                       # 태그그
club                           # ManyToMany
```
