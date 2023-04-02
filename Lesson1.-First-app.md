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

![MTV](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAQMAAADCCAMAAAB6zFdcAAABU1BMVEX///9Pgbz8/Pz//v8AAADI1eM8Z5tPgb5Og7v1+/z///1TcZtPgbj4+PhQgL11jadJaY7h4eHx8fGYqbnp6elGdapFbqc5ZJPZ2dnZ5O1FZJDu9vjS0tLn5+dMTEzBwcGlpaWNjY0uLi5qhKVvb2+pucqsrKzJyck3Nzd+fn62trZcXFxQUFBCQkJ7e3skJCQWFhacnJwcHBxnZ2czMzMQEBDs//9SfsFScKBsl8eMrNXA3u7N6vp7nsNsjLVGebVMhLWqytSvz+WbvtRdirp/qchff65NdJlSaogsS3Nng6hce45BdKE5XoRgdJf8/vPR3OWJn7WToKnb4/E1VoWAj523xtNmeIZyhp7E3e+Stdevz9652N1wir2Ds9d4nLqatcuFmKKXrc+zyOTK5OW64/dnk7a61fGkudVheKyPnrhEbrKixeqUuciBl8OTuONfiZ7jlfbcAAAf80lEQVR4nO1d/WPaRtJeyXIkiCRHCkpEzbcx3xjjDxQshBS+0vO5rbn2fAGSwmu7xO0lvf7/P70zK7AhwdjJ1TbpMbGxhHZXmmdnZ5+d3VUIWcpSlrKUpSxlKUtZylKWspSlLGUpS7l3YdmJY8JefosyOpqffzLP5XfS6JR1L9MrVykfXthJtaZVvDxzIWDHidnrkWBn57kUvCBdAbEgMvUoLKt+dIWdSnbjg0/lmfreBUDPJBQ4UTOJ5CKhUEhMPHmGg0dUR4+X2d9yrTa+HyDxLIUgvgXfpzguqpKrCnetnJ4n9tNunt19ncS4/cIOpN3PYCqJS4a5bIgrEpULZbn8AjUGeCbJfWwQX0QiAc61VlLc5wL4fYDjwiSB34IeYRLlono4FaWZL5sGS1s9IdF9Tsc8ScyTTCZ30slkMJfFAjOcqoKZFTmJDYJFwPWFEcCASMmwStWWFFYFW/BRfYqhbJxWaTqWgbrLENQDHh4Nhx3ZgRpO4lFQVcO0GUVz2S3Mk43uUB33IjQXpoHC0EGoaGoAWar4IOrOFLTNVCzLURV0jkQ4EHpSTCWh8omPUwqgfzaHemyBGUy0+AiXL2CFbmX3OapTNB+G6yTIKfg1ixiAhQB+rMq5LiDsmpmL6YIIPDs+tmsHOodmPG4LMcJFQK0U2QEdwpyPoB7x/CgjOzLoNIe/GdcfQGKwExINEdfWYxH8xDwZxIYkoSVBTiWS2lscd4AY6FxxZNouBuwlBtEYJMiQbcAAdcvApd3cOCcLloLtAIBJZ8klBmnwdgDAJAZJwG93C49CoQCmTHDhm6jGfQracHiHK05iwI4xUDgdIaEYxEPgGcDsC+OcLNnaxe4UtE3HrzDQOQUNaxIDFvBD/0pILkqdQgISSIuFAbZS+sjKqC1QAQxIPg1PjRgQ6B4AEXx8hbYDCZSO7gHlCYJ2gIErgAGJRUPFMQbUJ0JbyYV33P42Sc+VyH2pdyvBtgAtwXVRaAcBMNyxHYD1o8oUAzaWj6GD207B9UQRKz556Q8mMUhwXPAjDAJc3u1MM/RbVk/cq443CWAQ4XJciFY+YMBKhVG/EN2H2uawO3ABSkNSMGQFKBJXCFCcohzwICAE0ChciRbQ5SMfcDHYplbGkh2kDXi3EHGLku5Tx5skCPr6wvqIDEOlA1tQ6Inqgw8fwhGkTyyNEhElqYzbsi8ZYMdJZ+Whh4CBTxlldROqyh1q9CUyGs1Nf3XbrJ+T+jLl4nhDV9gRCJOjx8srE3+mUkwMkUd8mczOc5mMnRp1LVC/uJSlLGUpS1nKUpaylKUsZSlLWcpS/tdlYhJ4/pQ/OzOWNDPlVCp2+mdmuOWTUtlZARR2xuGXxlkuw3wse6m9L4hxYlVxJ4jJ1UT45X1YZRzrV9RxoGf8ybIRhRTVSyUDOIdMVJWVoBAfUX0+X1D14Xe+qTUKkDgZnoCWHa3AYNXoFF7uHzceKfmID4vFqVmf8qVR1zEGGNweSZDL5fM6SYYmAmYf1QxbCJIIvWU68mmJ2SQpXBWXobMpcS7IYlQ5uJXbToUiMZyx5ybiaSwpSiQS/aSspE7UAvlUdmkkO835tjB0ndJJupDd+aK4qxS4xMAHYAaoWgqHMyispEJ1JxFgNoB2oeuqBBnofaA+ffs61jV8p2IinBKEwnx4vJsksSB8jTgoeoZORWdx5kXNxzCsHgYw4CyBc2mqBMUEk1ieIiWiPgyoS5hTZQNga1K8qKp79MFUDF5LUtB95GyuiOUVlEAKnnCHJELwJzhDxfkCtZPjxlMdnM+3n93No1kGca4zF4bCI7tpgHsvu8UBzvFdLunb2crFcd0Apxa5XZxDSGeUFCrEkmhoazeZhZqmGPh8sWg+QSJ78UKaPnNmn5BIBOyLxAEDHeo2h3NpiVgoE8ZcRS4eTuzs5qNEjUVDEbKbz0La5F4oqnK53Zgk5aOpCAnHdkN0GjLnlpdSyH4Q7Sef/BIbwAUSsdEMBsUATLOA1UAxiGf0ECoL+qSSpBhl4ZYFEk9gq4GK2FZJTMUJwGgm46438Y1m2KMRioG6FWGVAruvkiJ95mwgniEFNTXCgOzo6g5+n8jSbJCrIJFEHItJF1kwxXiE+p40LmSQyB7ipadIOEdY2oRygWyY7KjQpqJFbAqcwn6i4K0wIHp03IQAgzwhUE3UDli0gxBJ5rYKYQJYA9C59FacpMAQKeLbPlAIS4hmSHQb58GgZllWycWh8ikGuWw8npbgeTMuBskAPDbZG2NQjGaofSTAhvTcFuSC8uAEMMhmt+JpLASNMp0g6h4hoQCJ7+6GSHiLSPsSxSCZDewSwECPqTHANPAlEEwLYAC3SiEG6A8CHAnkCbTe+AgDKRWGR99NEInDngDswMUA6gm+ksBDgLoS1E10ZAdxbCkS5yPRLUwHVwqFJJaIRQLQezl9jEGO5tqhPhHtIIIXEAPiYhBDDMAClNQEBuB3d3RSgDpMxcE1RMGefD5J/W9m5LigAreKBcD+FS6bSwUI2EE0F+fA4qCrS5N8Lpv1KdvxVBRVAt2wxsHBZRLZ3V1qzqlsPJHfKkSwX9gP+nbiu1FSjGXBgbASCYVJEZsTYkA7y1CBNh3sCiL5rf0IlJcBQMAIfYV4PIqgYYLwdlrdBscf8G2nc3mS2aWIE7RGnN3Eqcsi+HNWzcayBb2Yu0HNuQKV6/7gejAV15gABqwSlCT8UpKUHG2b6MXRXWNChfbMgJniTh4FFfoLGTAPJA1CSiVIaKHwnURvgF2JexNKLCSckae5oGg8wbvpwDrU0bovJUgfDLofXYJ+SSXuakBaEKYePSBQD4U+138DwrRAx7yTmDgjamo3nvdNpmA/zkE+phHTF9kJvnfzmtNPUlxLFecS2v9KWMn30bnqW6TVsvch7McKXy1B/p+RWfr+r9nBUpbyReIlK/CxQn+889J5x5fnJlsYmVhs4nbm4z7u06Re78rKCnywXsLOUQ7SeFZ+8K4gEF7vqD+dXJcydZ8HlmQEyYtSHG9PgJOt0Zp9JJQzhNav17v+1ENVnC1E8p6sEjclZlKLyExJIkyuMMiOTgKhmfe5P9nl8Emy3MRQJD0iTcG9mTncql3//tsbSt78G4IALYayQC7F4gK/7IRt7Y7W6OsPjkEaBiHBXEgnShoJvhIvwsBZjcKAJ5ialcGFoLTx7MXT+XKo/QQgrLhuQ0llAeU4jnj0LRxM6fEI2EF4K6ouAAbhmI+kwzCY3g/rsTDZzyS5BAllfCndNwsDhID1rv/9iLe1eWLbNi9+twqOgTYHJRaOE6mQzBF1P6nvBwgXznDJQCiYyS4ABskIxk3yejiLIUF9D9uCj0tEckV1VlvAxv7D+veaIDiMLDDXCs8IgsF8t4pGADAoBcKRYjGQw/gJDCLRB+wmt+KRIsc+PAZhtQDj2pQe3oUBbFxPIQa4KD2g+mZjsOL9wfP6mSyIgIF4nQiOLIsM8+TYA33pCov+NR0pSGAHkS0MJiSziEE8GgjoD28H2Qw4RB9goHKKmg+znKLsJ9jtABuUrsMAegPPa42xtRfas2tFe2)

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

