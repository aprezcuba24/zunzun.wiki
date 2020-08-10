# Services
A service class allows us to implement any logic that we need. For example, if we want to create a bridget to Paypal, we can create the service PaypalService. To do that we can run this command.
```
python manage.py maker service Paypal
```
The command will create this file `app/services/paypal.py` with this code:
```python
from injector import singleton, inject


@singleton
class PaypalService:
    @inject
    def __init__(self):
        pass
```
Inside this class we can write any code that we need and use it in wherever we want. We just need inject in the constructor of other class.

To ilustrate this, we can create a method that returns if the services is payed or no.

```python
from injector import singleton, inject


@singleton
class PaypalService:
    @inject
    def __init__(self):
        pass

    def is_payed(self, name):
        if name == "Ton":
            return True
        return False
```
Then we can use it in a controller
```python
from zunzun import Response
from main import router
from app.services import PaypalService


class ActionClass:
    def __init__(self, paypal_service: PaypalService):
        self.paypal_service = paypal_service

    @router.get("/<name>")
    def hello(self, name):
        if self.paypal_service.is_payed(name):
            return 'It was payed'
        return "It wasn't payed"
```