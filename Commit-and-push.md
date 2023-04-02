При создании проекта для подключения гита в терминале выполнить последовательно:


(установка -> запуск -> инициализация)


`$ apt-get install git`


`$ git init`


`$ git config --global user.name Nastya880`


`$ git config --global user.email yourEmail@gmail.com`



В папке проекта с помощью создать файл .gitignore:


$ vim .gitignore


Содержимое файла:


_*.pyc _

_*~ _

___pycache__ _

_myvenv _

_db.sqlite3 _

_/static _

_.DS_Store_


 



Детализация по добавленным / не добавленным файлам:


`**$ git status**`


# Добавление файлов в проект:


`****$ git add -all****`


`$ git commit -m "my app first commit" `


`**$ git remote add origin https://github.com/Nastya880/djangoLearning.git**`


`**$ git push -u --force origin master**`

Материал взят с [помощника Питона](https://pythonpip.ru/django/kak-zagruzit-proekt-django-na-github)