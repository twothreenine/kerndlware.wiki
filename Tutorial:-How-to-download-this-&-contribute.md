1. Download and install [github software](https://desktop.github.com/)
2. Create yourself a github account / sign in
3. Join this repository and download it
4. Download [python 3.5.2](https://www.python.org/downloads/release/python-352/) (for example "Windows x86-64 executable installer"). Important: At installation, check the option "add this... to PATH". Otherwise you have to add it yourself which is a bit complicated.
5. Open your favorite command-line interpreter (for example [Cmder](http://cmder.net/)) to that path where you downloaded the repository (or go there by entering something like:   cd D:\kerndlware   for example. cd = change directory)
6. Enter in cmder:
`pip install -r "requirements.txt"`
This will install all the required extras
7. Enter in cmder:
`python manage.py runserver`
This will run the programm on your local computer.
Open your favorite browser and go to the url `http://127.0.0.1:8000`
Now you should be able to use the programm.

8. If you want to view or edit the code, go to the path where you downloaded the repository and open the code files, e.g. core\models.py, in your favorite text editor, for example [Sublime Text](https://www.sublimetext.com/)
If you edit the code, save the file, have the server still running, and refresh the respective page, you should see the differences you've made.
9. Changes regarding the models (adding an model field or a whole new class in models.py) have to be migrated to the database file via commands (one by one):
`python manage.py makemigrations
python manage.py migrate`
(some changes, including making a class a subclass of another class, are not migrated so easily)

I work with Windows 7 and can't help very much if you have a problem due to using a different operating system.