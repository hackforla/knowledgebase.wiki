Once you have the model name and the field, follow the instructions below.
1, Create model.  Look for model TopicArea for an example.
  - Modify **kb/model.py**
  - Run from terminal
 ```
 python manage.py makemigrations
 python manage.py migration
```
1. Add code for displaying on screen.  You can manually edit **kb/api/admin.py** using TopicArea as an example or run
 ```
python manage.py autogenerate_admin <ModelName>
```
 - Verify you can add and list asset types from admin screen
1. Add serializer to specify which fields are returned.  You can manually edit **kb/api/serializers.py** using TopicArea as an example or run 
```
python manage.py autogenerate_serializers <ModelName>
```
  - [ ] kb/api/views.py - Add view
  - [ ] Veri
