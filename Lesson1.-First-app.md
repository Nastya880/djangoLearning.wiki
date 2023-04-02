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

![MVC](https://hsto.org/storage2/3c9/08c/28b/3c908c28b274e91c7043e3047465288c.png)
[Django MTV](https://towardsdatascience.com/working-structure-of-django-mtv-architecture-a741c8c64082) – Django реализация MVC паттерна Model-Template-Controller



**Model <- данные:  сохраняет, фильтрует, обновляет... -> Model**

**View <- представление: то, что видит пользователь -> Template**

**Controller <- взаимодействие: обрабатывает -> View**

Пример: пользователь вводит юзернэйм и пароль -> данные отправляются контроллеру -> контроллер решает, что их нужно обновить -> отправляет запрос в Model ->  Model записывает -> отправляет обновление во View -> View отправляет пользователю

![MTV](data:image/png;base64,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)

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

`from django.contrib import admin from django.urls import include, path`

`urlpatterns = [`

`path(‘lesson_1/', include(‘lesson_1.urls')), path('admin/', admin.site.urls),`

`]`

**Открыть ссылку http://localhost:8000/lesson_1/**

