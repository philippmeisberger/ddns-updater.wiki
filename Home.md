# Configuration
* Edit */etc/ddns-updater/ddns.conf*

## Section DDNS
* `server`: The domain name of DNS server providers (without "http://") e.g. *dyndns.strato.com*.
* `server_path`: The URL path to the DNS server directory e.g. */nic/update*.
* `username`: Account name at DNS server provider.
* `password`: Password for account at DNS server provider.
* `hostname`: The domain that should be provided.
* `ip`: _DO NOT EDIT THIS_: It is maintained by DDNS Updater and contains the current IP
* `external_ip_server`: An public available webserver that sends the current IP, e.g. *checkip.dyndns.com*. Self-hosted servers are also possible by using the simple PHP script *checkip.php* provided by DDNS Updater.
* `external_ip_server_path`: URL path to the directory where the PHP script is located e.g. */*
* `use_regex`: (Optional) Set to `True` to extract the IP address out of HTML formatted HTTP response e.g. when using *checkip.dyndns.com* in `external_ip_server`. When using self-hosted server with *checkip.php* script set to `False`.

## Section Mail
* `notify`: (Optional) Set to `True` to enable e-mail notifications like successful IP address updates or errors. Please configure following value or set to `False` to disable notifications. Then the following configuration is not necessary.
* `smtp_server`: SMTP Server to send the e-mails from.
* `port`: Port of the SMTP server e.g. 587 or 465.
* `username`: E-mail account name.
* `password`: E-mail account password. Don't worry: TLS is used during exchange!
* `recipient`: E-mail account that should receive the notifications.
