Collezione API scheda v1, provenienti da php.


request.php

| Nome       | Endpoint           | Tipo  | Richiesta | Risposta | Note |
| ------------- |:-------------:|:-------------:|:-----:|:-----:|:-----:|
| Leggi tutto | request.php | POST | a: "r" | S1\|0\| | risposta in formato \|parametro\|valore |
| Invia autenticazione Badge al backend | provider_response.php | POST | data={"req":"authenticated","s_id":"001020305679","u_id":"Giampietro1","wh":2500,"err":0} | {"req":"authenticated","s_id":"001020305679","u_id":"Giampietro1","wh":2500,"err":0} | controlla wh |
| Scrivi log | write_log.php | POST | f=lampionet.log&l=[Thu Jun 24 2021 11:03:57 GMT+0200 (Ora legale dell’Europa centrale)][Telemar][SimulateAuthenticationResponse][{"req":"authenticated","s_id":"001020305679","u_id":"Giampietro1","wh":2500,"err":0}]
| Imposta luminosità schermo | request.php | POST | a=w&p=800\|162.5625 | S | S=successo |
| Imposta luminosità schermo (25%) | request.php | POST | a=w&p=800\|162.5625 | S | S=successo |


