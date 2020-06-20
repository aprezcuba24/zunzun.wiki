# Controller

The controller receives the request from the users and create a response from them.

To create a controller we can use this command.
```
python manage.py maker controller
```
This command receives an argument, with the name of the controller, and an option with the route. By default the route will be "/".

For example, if we want to create a controller named "Color" with a route "/color", we can use this command.
```
python manage.py maker controller Color --route="/color"
```
This command will create the file `app/controller/color.py`, with the following code.
```python
from main import router

class ColorController:
    @router.get('/color')
    def index(self):
        return "ColorController Index"
```
Also, it will update the file `app/controllers/__init__.py` to include the import.
```python
from .color import ColorController  # noqa
```
We also can create a controller into a folder. For example, if we want to create the color controller into a setting folder, we can run this command.
```
python manage.py maker controller setting.Color --route="/color"
```
And the command will create the file `app/controllers/setting/color.py`.

## Dependency Injection
Zunzun framework uses the inject library to implement dependency injection pattern. For this reason we can inject dependencies into constructor controller or directally into the acctions.

For example, suppose that we have two services, one named RoleService and other named UserService. We can inject both services in the controller.
```python
from main import router
from app.services import RoleService, UserService

class ColorController:
    def __init__(self, role_service: RoleService):
        self.role_service = role_service

    @router.get('/color')
    def index(self, user_service: UserService):
        return "ColorController Index"
```

## Route parameters
We can use route parameters. Suppose we want to create a controller to greet a user.
```python
from main import router

class GreetController:
    @router.get('/greet/<name>')
    def index(self, name):
        return f"Hello {name}"
```
To know more about route see https://werkzeug.palletsprojects.com/en/1.0.x/

## Request-Response
We can receive the request as a parameter and return a response if we want.
```python
from main import router
from zunzun import Request, Response

class ColorController:
    @router.get('/color/<name>')
    def index(self, name, request: Request):
        # Some operations with the Request
        return Response(f"Hello {name}")
```
