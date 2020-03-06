The redlure-console API, redlure-client web UI and redlure-worker APIs should not be left open to the internet. These are currently running on development servers (workers spin up phishing sites with gunicorn3 instead of a dev webserver). I recommend applying firewall rules to your redlure infrastructure so that only necessary traffic is allowed.

## Firewall Rules for the Console Server (running the redlure-console and redlure-client)
<img src="/redlure/redlure-console/assets/console-firewall.png">