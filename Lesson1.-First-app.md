# [1. Преимущества Django](https://habr.com/ru/post/473042/)

* Полноценный фреймворк всё-в-одном (есть много инструментов и ресурсов, доступных с "коробки"; в базовом приложении уже есть админ-панель, обработка пользователей, Django-ORM для БД)
* Обширное комьюнити (YouTube,  DropBox, Instagram)
* Шикарная документация
* Широкая востребованность Django
* Легкость настройки и установки

# [2. История Django](https://zavod-it.ru/blog/useful/history-of-django-framework/)

Создан в 2003г Адрианом Головатым и Саймоном Уллисоном, опубликован в 2005г. под лицензией BSD.

Текущая версия Django 2.2 вышла 07.2019 и будет поддерживаться до 08.2022

Нужно стараться **максимально не дублировать код и в целом придерживаться принципов Python**:

**`$ python`**

**`>>> import  this`**

> _****The Zen of Python, by Tim Peters****_

> _****Beautiful is better than ugly.****_

> _****Explicit is better than implicit.****_

> _****Simple is better than complex.****_

> _****Complex is better than complicated.****_

> _****Flat is better than nested.****_

> _****Sparse is better than dense.****_

> _****Readability counts.****_

> _****Special cases aren't special enough to break the rules.****_

> _****Although practicality beats purity.****_

> _****Errors should never pass silently.****_

> _****Unless explicitly silenced.****_

> _****In the face of ambiguity, refuse the temptation to guess.****_

> _****There should be one-- and preferably only one --obvious way to do it.****_

> _****Although that way may not be obvious at first unless you're Dutch.****_

> _****Now is better than never.****_

> _****Although never is often better than *right* now.****_

> _****If the implementation is hard to explain, it's a bad idea.****_

> _****If the implementation is easy to explain, it may be a good idea.****_

> _****Namespaces are one honking great idea -- let's do more of those!****_

# [ 3. Что такое MVC](https://ru.hexlet.io/blog/posts/chto-takoe-mvc-rasskazyvaem-prostymi-slovami)

**MVC** - Model-View-Controller - паттерн программирования

**User (uses) -> Controllers (manipulates) -> Model (updates) -> View (sees) -> User**

> Model - реагирует  на команды от контроллера

> View - представление для пользователя

> Controller - управляет данными

[Django MTV](https://towardsdatascience.com/working-structure-of-django-mtv-architecture-a741c8c64082) – Django реализация MVC паттерна Model-Template-Controller


**Model <- данные:  сохраняет, фильтрует, обновляет... -> Model**

**View <- представление: то, что видит пользователь -> Template**

**Controller <- взаимодействие: обрабатывает -> View**

Пример: пользователь вводит юзернэйм и пароль -> данные отправляются контроллеру -> контроллер решает, что их нужно обновить -> отправляет запрос в Model ->  Model записывает -> отправляет обновление во View -> View отправляет пользователю

# 4. Подготовка окружения и установка Django

Чтобы проект был изолированным от других Django-проектов, нужно использовать виртуальное окружение:

Для установки виртуального окружения запустить команду **`pip install virtualenv`**

Для создания виртуального окружения запустить в нужной папке **`virtualenv ENV`**

После активации все настройки действуют только в окружении

Активировать созданное виртуальное окружение: для этого **вызвать скрипт `activate`** из папки Scripts для виндовс или из папки bin на unix

Для установки Django нужно запустить команду **`pip install Django`**

Для проверки версии `pip list`

Django project (проект) – это набор настроек и приложений для конкретного веб-сайта


***

> 1. Установка Python с официального сайта

> https://www.python.org/downloads/

> 2. Создание виртуального окружения и его активация

>  pip install virtualenv

>  virtualenv ENV

> (Windows) ENV\Scripts\activate

> (unix) ENV\bin\activate

> 3. Установка Django: pip install Django

***






# 5. Пример создания проекта

Django app (приложение) – это веб-приложение, которое делает что-то конкретное. Один Django-проект может содержать много Django-приложений. Одно Django-приложение может быть в разных Django-проектах.

Для создания нового Django-проекта необходимо выполнить команду в консоли:

**`django-admin startproject <имя проекта>`**

_Django-проект состоит из основных управляемых файлов: manage.py, urls.py (все линки и урлы), settings.py, wsgi.py (для теплая приложения)_

**ЗАПУСК ТЕСТОВОГО СЕРВЕРА:**

**`python manage.py runserver`**

Параметры запуска python manage.py runserver [IP][PORT]. По умолчанию 0:8000

**http://127.0.0.1:8000/** - ссылка в браузере на главную страницу приложения по умолчанию. **http://localhost:8000/** - работает аналогично

**Для создания нового Django-приложения** необходимо выполнить команду в консоли:

`**python manage.py startapp <имя приложения>**`

_Django-приложение состоит из основных управляемых файлов: models.py (структура БД в виде классов), views.py (обрабатывает все запросы и отправляет ответы), urls.py_

Для подключения модуля необходимо в файле настроек Django-проекта (settings.py) в массиве INSTALLED_APPS добавить название Django- приложения.

**Один проект может содержать много приложений. Одно приложение может быть в разных проектах**

# 6. manage.py

* Работает также как django-admin, но при этом также:
* Добавляет создаваемые проекты в sys.path
* Настраивает переменную окружения DJANGO_SETTINGS_MODULE для использования settings.py файла приложения

Для того, чтобы запустить приложение, нужно выполнить команду: `python manage.py runserver`

Для вывода простейшей HTML-страницы нужно изменить файлы urls.py в папках Django-проекта и приложения, а также файл Django-views.py в папке приложения

Запуск тестового сервера

`python manage.py runserver`

Параметры запуска:

python manage.py runserver [IP]:[PORT] python manage.py runserver 0:8000

0 – это сокращение для 0.0.0.0

# 7. Создание Django приложения

`python manage.py startapp lesson1`

**Редактирование lesson1/views.py**

`from django.http import HttpResponse`

`def index(request):`

`return HttpResponse("Hello, world!")`

**Создание lesson1/urls.py**

`from django.urls import path from . import views`

`urlpatterns = [`

`path('', views.index, name='index'),`

`]`

**Редактирование djangoLearning/urls.py**

from django.contrib import admin from django.urls import include, path

urlpatterns = [

path(‘lesson_1/', include(‘lesson_1.urls')), path('admin/', admin.site.urls),

]

**Открыть ссылку http://localhost:8000/lesson_1/**

