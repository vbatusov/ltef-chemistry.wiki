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

## Building Indigo

```
sudo yum install cmake
sudo yum install freetype-devel
sudo yum install fontconfig-devel
sudo yum install gcc
sudo yum install gcc-c++
git clone https://github.com/ggasoftware/indigo.git
cd indigo
python build_scripts/indigo-release-libs.py --preset=linux64
python build_scripts/indigo-release-utils.py --preset=linux64
python api/make-python-wrappers.py 	// result is in dist/indigo-python-1.1.12.zip
```
Then unzip indigo-python-1.1.12.zip anywhere as long as Python can find it.

## Developing the web app [>>](http://docs.pylonsproject.org/projects/pyramid/en/latest/quick_tutorial/index.html#quick-tutorial)

1. Create directories and set up virtual environment

 ```
cd
mkdir ltef
export VENV=~/ltef/env
virtualenv $VENV
 ```
