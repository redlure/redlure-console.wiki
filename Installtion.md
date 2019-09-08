# Installing Redlure Server
Redlure's server requires Python3.7 and `pipenv` is used to manage dependencies. The server does not require root privileges to run. To install the server on your system run the following commands:

```
pip3 install pipenv
git clone https://github.com/redlure/redlure-server.git
cd redlure-server
pipenv install
pipenv shell
./redlure-server.py
```
# SSL
The first time you run the server it will initialize the database and generate SSL certs. Custom SSL certs can be specified in the config file.
