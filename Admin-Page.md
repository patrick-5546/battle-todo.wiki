To contribute to this project, please reach out to pcreighton429@gmail.com.

## Viewing Model Objects stored in the database
* To view and manage the `Team`, `Player`, `Todo`, and `Task` objects currently stored, will need to create a super user account: [Introducing the Django Admin](https://docs.djangoproject.com/en/3.1/intro/tutorial02/#introducing-the-django-admin)
![image](https://github.com/patrick-5546/battle-todo/blob/main/Screenshots/Admin.png)

## Modifying Model Fields
* If Model fields are modified (added, renamed, deleted), the database will need to be updated: run `python manage.py makemigrations`, then `python manage.py migrate`