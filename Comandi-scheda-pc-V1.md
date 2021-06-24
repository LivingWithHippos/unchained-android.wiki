Lista di comandi e cartelle utili per utilizzare la scheda.

Cartella server: /var/www, viene servito il file index.php

Il servizio è in /etc/init.d/lampionet_services, `/etc/init.d/lampionet_services restart` per riavviarlo

```shell
Lampionet:/lampionet# ls
bin  check_serv.sh  cron  http  install  logs  service
# binari con i driver:
Lampionet:/lampionet/bin# ls
blr_gfxapp  blr_lampionet  blr_lampionet_d  lognayax.txt  srv_nayax  srv_nayax_old
```
check_serv.sh controlla che i servizi stiano girando

Lampionet:/lampionet/http# è un simlink a /var/www

```shell
Lampionet:/lampionet/install# ls
apt-cache  interfaces  lampionet_services  lighttpd.conf  ntp.conf  php.ini  upgrade  zoneinf
```

Contiene gli script e i file di installazione. con upgrade viene reinstallato il tutto