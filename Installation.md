# Installing the Redlure Console
Requires Python3.7 and uses `pipenv` to manage dependencies. The server's functionality does not require root privileges to run but may need them to access custom SSL certs or listen on the desired port. Use the following commands to install the console:

```
apt-get install python3.7
pip3 install pipenv
git clone https://github.com/redlure/redlure-console.git
cd redlure-console
pipenv install
sudo pipienv run ./redlure-console.py
```

If you need to install Python3.7:
```bash
sudo apt update
sudo apt install software-properties-common
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt install python3.7
python3.7 --version
```

## Configuration
Make changes to `config.py`:
* Set `CERT_PATH` and `KEY_PATH` to custom SSL certificates (recommended)
* Set the value of `SECRET_KEY` (a suggested random value will be given on startup if not set)

## Default Login
Use the username `admin` and the password `redlure` the first time you log in.
