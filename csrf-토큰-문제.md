csrf 미들웨어도 삭제해보고 뭘 많이 해봤지만 해결이 안됐다.

결국 다 삭제해고 다른 글에서 해결책을 찾아냈다.


[https://stackoverflow.com/questions/26639169/csrf-failed-csrf-token-missing-or-incorrect](https://stackoverflow.com/questions/26639169/csrf-failed-csrf-token-missing-or-incorrect)

he easiest way to solve this error, I found on [here](https://overcoder.net/q/17018/django-rest-framework-%D1%83%D0%B4%D0%B0%D0%BB%D0%B8%D1%82%D1%8C-csrf). It works for me perfectly.

Steps:

Inherit the SessionAuthentication class:

```python
from rest_framework.authentication import SessionAuthentication, BasicAuthentication 

class CsrfExemptSessionAuthentication(SessionAuthentication):

    def enforce_csrf(self, request):
        return  # To not perform the csrf check previously happening
```
Then in the APIView you have created, do this:

```python
class Object(APIView):
    authentication_classes = (CsrfExemptSessionAuthentication, BasicAuthentication)

    def post(self, request, format=None):
This will keep you logged-in and your CSRF token will no longer be checked for this APIView.
```