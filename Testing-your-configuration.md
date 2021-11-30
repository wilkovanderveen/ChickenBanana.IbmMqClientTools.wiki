## Use the MQ Developers edition
For developers it is possible to directly install IBM MQ on your development machine: see https://developer.ibm.com/articles/mq-downloads/ for more information.

### Debugging connection errors

1. Through the MQ logging (in `%ProgramData%\IBM\MQ\qmgrs\QM1\errors`)

### Debugging SSL Issues

Using the `AMQSSSLC` ssl connection test application you can check if your SSL setup is correct. The example below is trying to connect to the queue manager `QM` (-m QM1) using the connection `DEV.APP.SVRCONN` on server `localhost` with the keyrepository located in `C:\ProgramData\IBM\MQ\qmgrs\QM1\ssl\key` using the SSL certificate with label `ibmwebspheremq` and a cipherspec `TLS_RSA_WITH_AES_128_CBC_SHA256`  
```cmd
AMQSSSLC -m QM1 -c DEV.APP.SVRCONN -x localhost -k "C:\ProgramData\IBM\MQ\qmgrs\QM1\ssl\key" -l ibmwebspheremq -s TLS_RSA_WITH_AES_128_CBC_SHA256
```

If the output looks like below, and you do not have errors in your MQ error folder, you have correctly configured SSL on your MQ Client

```
Sample AMQSSSLC start
Connecting to queue manager QM1
Using the server connection channel DEV.APP.SVRCONN
on connection name localhost.
Using SSL CipherSpec TLS_RSA_WITH_AES_128_CBC_SHA256
Using SSL key repository stem C:\ProgramData\IBM\MQ\qmgrs\QM1\ssl\key
Certificate Label: ibmwebspheremq
No OCSP configuration specified.
Connection established to queue manager QM1
Sample AMQSSSLC end
```


