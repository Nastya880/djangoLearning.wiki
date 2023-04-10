Установка psycopg2 на macOS через 

pip install psycopg2

вызывало ошибку: 

Collecting psycopg2

  Using cached psycopg2-2.9.6.tar.gz (383 kB)

  Preparing metadata (setup.py) ... error

  error: subprocess-exited-with-error
  
  × python setup.py egg_info did not run successfully.

  │ exit code: 1

  ╰─> [25 lines of output]


Решила проблему последовательно выполняя команды: https://bobbyhadz.com/blog/python-note-this-error-originates-from-subprocess