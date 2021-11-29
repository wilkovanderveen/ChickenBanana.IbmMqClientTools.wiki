## Use the MQ Developers edition
For developers it is possible to directly install IBM MQ on your development machine: see https://developer.ibm.com/articles/mq-downloads/ for more information.

### Debugging connection errors

1. Through the MQ logging (in `%ProgramData%\IBM\MQ\qmgrs\QM1\errors`)

### Debugging SSL Issues
```cmd
AMQSSSLC -m QM1 -c DEV.APP.SVRCONN -x localhost -k "C:\ProgramData\IBM\MQ\qmgrs\QM1\ssl\key" -l ibmwebspheremq -s TLS_RSA_WITH_AES_128_CBC_SHA256
```

