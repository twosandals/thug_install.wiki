How to install Thug Python client honeypot on Ubuntu!!!!
After playing around with Thug, the Python low-interaction Honeyclient, I have decided to write a proper installation guide for it since the official one does not work.
The following are the steps I used to successfully install Thug on a VPS running Ubuntu Server 12.04 LTS. This procedure will install Thug at “/opt/thug/”.
1.	Install some dependencies;
	sudo aptitude install git subversion build-essential autoconf libtool libboost-python-dev libboost-all-dev python-setuptools mongodb
2.	Clone Thug itself from its repository on github
	cd /opt/
	sudo git clone git://github.com/buffer/thug.git
3.	Checkout V8 source code from SVN:
	sudo svn checkout http://v8.googlecode.com/svn/trunk/ v8
4.	Patch it:
	sudo cp thug/patches/V8-patch* .
	sudo patch -p0 < V8-patch1.diff
5.	Set the environment variable V8_HOME with the V8 source code absolute path
	export V8_HOME=/opt/v8
6.	Checkout PyV8 source code from SVN:
	sudo svn checkout http://pyv8.googlecode.com/svn/trunk/ pyv8
7.	Install PyV8:
	cd pyv8
	sudo python setup.py build
	sudo python setup.py install
8.	Insall some python libraries
	sudo easy_install beautifulsoup4 html5lib jsbeautifier python-magic requests requesocks rarfile cssutils zope.interface httplib2 chardet pefile pymongo
9.	Install Libemu and Pylibemu
	cd /tmp/
	sudo git clone git://git.carnivore.it/libemu.git
	cd libemu	
	sudo autoreconf -v -i
	sudo ./configure --prefix=/opt/libemu
	sudo make install
	cd /opt/
	sudo git clone git://github.com/buffer/pylibemu.git
	cd pylibemu
	sudo python setup.py build
	sudo python setup.py install
10.	Install Androguard
	sudo git clone git@github.com:androguard/androguard.git
	cd androguard
	python setup.py install
Some more dependencies 
11.	Download, unpack and install yara
	sudo wget https://pypi.python.org/packages/source/y/yara/yara-1.7.7.tar.gz
	sudo tar –xvzf yara-1.7.7.tar.gz
	cd yara-1.7.7
	sudo python setup.py install
	sudo python setup.py test
	yara-ctypes –h
12.	Install pydot
Due to the changes in pyparsing from 1.x to the 2.x release. To install pydot using pip, first uninstall the older version of pyparsing:
	pip uninstall pyparsing
	pip install -Iv https://pypi.python.org/packages/source/p/pyparsing/pyparsing-1.5.7.tar.gz#md5=9be0fcdcc595199c646ab317c1d9a709
	pip install pydot
13.	Install lxml
	sudo apt-get install libxml2-dev libxslt-dev python-dev
	sudo easy_install lxml
Execute Thug:
Sudo python /opt/thug/src/thug.py -h


In case you get the “ImportError: libemu.so.2: cannot open shared object file: No such file or directory” error, follow the solution as written below:

sudo touch /etc/ld.so.conf.d/libemu.conf
sudo echo "/opt/libemu/lib/" > /etc/ld.so.conf.d/libemu.conf
sudo ldconfig
