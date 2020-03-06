The redlure-console API, redlure-client web UI and redlure-worker APIs should not be left open to the internet. These are currently running on development servers (workers spin up phishing sites with gunicorn3 instead of a dev webserver). I highly recommend applying firewall rules to your redlure infrastructure so that only required traffic is allowed.

## Firewall Rules for the Console Server
This server is running both the redlure-console (5000) and redlure-client (4200)
<br><br>
<img src="/redlure/redlure-console/blob/master/assets/console-firewall.png" height="500px">

## Firewall Rules redlure-workers
Open any port you intend to phish on, here I use 80,443 and 4443
<br><br>
<img src="/redlure/redlure-console/blob/master/assets/worker-firewall.png" height="400px">