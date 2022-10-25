We use [letsencrypt](https://letsencrypt.org/) which is already installed on the edm-dokku2. We need to refresh the certification every 90 days. When it goes out of the date the link gives an error describing a certificate issue. 

Refreshing the certificate is done via the dokku command line interface on that server. To access the server you can ssh in through the IP address listed on the droplet page, or click on the "console" option on that page. 

Type `dokku letsencrypt` to see a list of options. You will want to auto-renew the `edm-data-engineering` app. 

You can read more about how to deploy an app with dokku on the [dokku docs](https://dokku.com/docs/deployment/application-deployment/), and exploring the dokku CLI is a good way to learn as well