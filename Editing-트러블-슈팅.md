‼트러블 슈팅
============
목차
1. 프론트 페이지 이동 문제
2. 플레이 리스트 생성 문제 
3. Many to Many field 데이터 serializer 문제
-----------------
## 1. 프론트 페이지 이동 문제

**1. 문제**
 - 회원가입시 정보를 입력하고 로그인 페이지로 넘어가지 않은 현상

**2. 해결**
 - fetch()함수의 .then 함수로 객체를 리턴 받아 문제 해결
 ```python
if (password_valid(password, password2)) {
        const response = await fetch('your url', {
            headers:{
                'content-type' : 'application/json',
            },
            method:'POST',
            body: JSON.stringify({
                "email":email,
                "username":username,
                "password":password,
            })
        }).then(window.location.replace("login.html"))
        alert("가입되었습니다!")
        console.log(response)
    }
    else {
        console.log("제출하지 않음")
        window.location.reload()
    }
```

***
## 2. 플레이 리스트 생성 문제
**1. 문제**
 - 사용자가 여러개의 플레이리스트를 가질 수 있지만 메인페이지에서 노래를 추천받기 위해서
사용자의 메인 플레이리스트 라는 개념이 필요

**2. 해결**
 - 로그인 후 처음 노래를 고르는 페이지에서 생성되는 플레이리스트를 대표 플레이 리스트로 지정하고
이것을 구분하기 위해 boolean Field로 is_main이라는 필드 생성

```python
user_musicplaylist_create_serializer.save(playlist_user=request.user, is_main=True)
```

## 3. Many to Many field 데이터 serializer 문제
**1. 문제**
 - 데이터를 보낼 때 ID값으로 보내짐

![image](https://user-images.githubusercontent.com/109218139/200447744-dcc7ef43-8808-4399-ad99-d7f6b3c04c43.png)

**2. 해결**
 - 해당 필드에 대한 serializer를 한번 더 실행해줌
![image](https://user-images.githubusercontent.com/109218139/200448017-61e6bbc5-1011-4631-a3d5-5ef1e1cf093a.png)
![image](https://user-images.githubusercontent.com/109218139/200448133-6f2f3392-98be-4725-a1d7-ed67e445f237.png)
