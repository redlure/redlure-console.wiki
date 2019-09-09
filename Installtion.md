# Installing Redlure Server
Redlure's server requires Python3.7 and `pipenv` is used to manage dependencies. The server's functionality does not require root privileges to run but may need them to access custom SSL certs or listen on the desired port. To install the server on your system run the following commands:

```
pip3 install pipenv
git clone https://github.com/redlure/redlure-server.git
cd redlure-server
pipenv install
sudo pipienv ./redlure-server.py
```
## Configuration
Make changes to `config.py`:
* Set `CERT_PATH` and `KEY_PATH` to custom SSL certificates (recommended)
