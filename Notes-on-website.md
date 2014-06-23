## TODO
* Properly package core python code for distibution using setuptools; in the meantime, use symbolic links to local git repo


## Setting up the remote server (Fedora 20)
1. Install setuptools

 ``sudo yum install python-setuptools`` - for installing Pyramid

2. Install git, gcc

 ``sudo yum install git``

 ``sudo yum install gcc`` - for one of the packages Pyramid builds

3. Download & install Pyramid [>>](http://docs.pylonsproject.org/projects/pyramid/en/latest/narr/install.html#installing-chapter)

 ```
git clone https://github.com/Pylons/pyramid.git
cd pyramid
sudo python setup.py develop
 ```

4. Install virtualenv (optional)

 ``sudo easy_install virtualenv``

## Developing the web app [>>](http://docs.pylonsproject.org/projects/pyramid/en/latest/quick_tutorial/index.html#quick-tutorial)

1. Create directories and set up virtual environment

 ```
cd
mkdir ltef
export VENV=~/ltef/env
virtualenv $VENV
 ```
Can't proceed due to firewall on the server; will have to wait till Monday