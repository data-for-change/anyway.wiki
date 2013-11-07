## Dev. Env. Setup Notes 

### OS X 10.9
1. Install pip: sudo easy_install pip setuptools
2. Install mysql connector source [instructions](http://dev.mysql.com/doc/refman/5.0/en/connector-odbc-installation-binary-macosx.html)
2a. This [script](http://www.macminivault.com/mysql-mavericks/) might help too, and also installing [full django stack](http://bitnami.com/stack/django)
3. git clone ...
4. dependencies:  pip install -r requirements.txt
5. run: python main.py


### Windows 7 64 bit
1. Install Python
2. Install [setuptools](http://www.lfd.uci.edu/~gohlke/pythonlibs/#setuptools) & [pip](http://www.lfd.uci.edu/~gohlke/pythonlibs/#pip)(package manager) and update PATH to python and python/scripts directories
3. Install [mysql connector binaries](http://dev.mysql.com/downloads/connector/c/6.0.html#downloads)
4. Install [VC2008 Express](http://download.microsoft.com/download/A/5/4/A54BADB6-9C3F-478D-8657-93B3FC9FE62D/vcsetup.exe) (alt: mingw)
5. git clone anyway from github
6. cmd to the anyway directory (e.g. cd C:\Users\Admin\Documents\PycharmProjects\anyway).
7. run "C:\Program Files (x86)\Microsoft Visual Studio 9.0\Common7\Tools\vsvars32.bat"
8. run: pip install -r requirements.txt
9. run: python main.py

We currently use PyCharm for devlopment