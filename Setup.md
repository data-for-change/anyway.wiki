## Dev. Env. Setup Notes 

### OS X 10.9
1. Install pip: sudo easy_install pip setuptools
2. Install mysql connector source [instructions](http://dev.mysql.com/doc/refman/5.0/en/connector-odbc-installation-binary-macosx.html)
  1. This [script](http://www.macminivault.com/mysql-mavericks/) might help too, and also installing [full django stack](http://bitnami.com/stack/django)
3. git clone ...
4. dependencies:  pip install -r requirements.txt

#### virtualenv setup
- sudo pip install virtualenvwrapper
- source /usr/local/bin/virtualenvwrapper.sh (add to ~/.bash_profile | ./bashrc (for Linux))
- mkvirtualenv anyway
- pip install -r requirements.txt
- workon anyway (each time you start working)

### Windows 7 64 bit
1. Install [Python 2.7](http://www.python.org/getit/)
2. Install [setuptools](http://www.lfd.uci.edu/~gohlke/pythonlibs/#setuptools) & [pip](http://www.lfd.uci.edu/~gohlke/pythonlibs/#pip)(package manager) and update PATH to python and python/scripts directories (e.g. PATH=%PATH%;C:\Python27\Scripts\)
3. Install [mysql connector binaries](http://dev.mysql.com/downloads/connector/c/6.0.html#downloads)
4. Install [VC2008 Express](http://download.microsoft.com/download/A/5/4/A54BADB6-9C3F-478D-8657-93B3FC9FE62D/vcsetup.exe) (alt: mingw)
5. git clone anyway from github (first install git, e.g. by installing [github for windows](http://windows.github.com/))
6. cmd to the anyway directory (e.g.> cd C:\Users\Admin\Documents\PycharmProjects\anyway).
7. run:> "C:\Program Files (x86)\Microsoft Visual Studio 9.0\Common7\Tools\vsvars32.bat"
8. run:> pip install -r requirements.txt

## Local First Run
1. Define connection string:
  * bash: export CLEARDB_DATABASE_URL='sqlite:///local.db'
  * windows shell: set CLEARDB_DATABASE_URL="sqlite:///local.db"
2. First time, create tables: python models.py
3. Populate the data (markers etc.) - python process.py
4. run app: python main.py (or: `foreman start` if you installed heroku toolbelt)
5. Browse: http://127.0.0.1:5000

## IDE
We currently use PyCharm for development (or not :)