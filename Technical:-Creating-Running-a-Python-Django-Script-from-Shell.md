- Create script in kb/scripts.  Do not use conditional statement `if __name__ = "main"`.  The Django runscript command does not use __name__.
- Execute this command:
```
python manage.py runscript kb.scripts.<script_name>
```
Script name does not include the "py" extension.  For example: `python manage.py runscript doit"`
