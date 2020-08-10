# Command
The command is the feature to implement command line application. For do that, Zunzun framework uses [click](https://pypi.org/project/click/)

For example, if we want to create a command named **Color**, we can run this.
```
python manage.py maker command Color
```
This command will create this file `app/commands/color.py` with this code.
```python
import click
from injector import singleton, inject
from zunzun import Command


@singleton
class ColorCommand(Command):
    @inject
    def __init__(self):
        super().__init__("color")
        self.add_option("--some-option")
        self.add_argument("some-argument")

    def handle(self, some_option, some_argument):
        click.echo(
            f"ColorCommand [some_argument: {some_argument}] [some_option: {some_option}]"
        )
```
This class can receive dependencies in the constructor.