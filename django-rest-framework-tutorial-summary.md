`settings.py`에서 INSTALLED_APPS에 'rest_framework'를 추가해야 rest를 사용할 수 있다. 

Models에는 입력 받을 필드들을 정의 한다.

Serializer는 http request와 response의 body를 json, xml의 형태로 변환(serialize) 혹은 반대로 변환(deserialize)하는 역할을 한다.

Model Serializer는 Model을 읽어와 update와 Create를 자동으로 만들어 준다.

`urls.py`로 처리할 view를 링크한다.

`views.py`에서 Serializer를 이용해서 처리로직을 구현한다. 

Request Object를 제공하며, `request.POST` 이외에 `request.data`를 이용하여 데이터 접근이 가능하다. 이렇게 하면 JSONParser을 통하지 않고 바로 사용 할 수 있다.

Response 오브젝트를 통해 클라이언트에게 응답할 수 있다.
```python
def foo(bar):
    ...
    return Response(data)
```

`status` 모듈 내에 status code를사용할 수 있다.

format suffixes type을 이용하여 response data를 content-Type에 Hard-wired시키지 않고 유연하게 처리 할 수 있다.

view를 함수, 클래스로 구성할 수 있다.
클래스로 구현하면 `mixins`, `generic`을 이용하여 views를 간단하게 구현할 수 있다. 
model 을 새로 추가하면 db를 다시 migrate해야된다.

특정 request에 정보가 추가로 필요하다면 특정 행동(ex. create)에 대해 추가로 요청되는 정보를 함수 안에 지정해 줘야 한다. 
특정 request에 권한이 필요하다면 permission 모듈을 통해 특정 행동에 대해 인증을 요구할 수 있다.


Browsable API를 이용하여 Django에서 제공하는 login from을 사용할 수 있다.

permissions.py에서 permissions모듈을 이용해 커스텀 permission을 만들 수 있다. 

pagenation을 통해 한페이지에 제공되는 정보를 여러개로 나눌수 있다.
```python
setting.py
...
REST_FRAMEWORK = {
    'DEFAULT_PAGINATION_CLASS': 'rest_framework.pagination.PageNumberPagination',
    'PAGE_SIZE': 10
}
...
```