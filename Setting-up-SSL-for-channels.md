First you need to create a client/server certificate or separate client and server certificates, depending on where you run the MQ client from.
If you are running the MQ client on the server which also has IBM MQ installed you can use one certificate for both ends. If you run the client and server on different machines you need to copy the certificate to your client or use a shared key repository.

# Server side
There are multiple ways to setup TLS/SSL for a channel. The easiest one is to use _MQ Explorer_.
1. Open MQ Explorer with an _administrative_ account
2. Navigate to the _queue manager_ you want to enable SSL for one or more channels.
3. Right click on the queue manager and click _properties_
4. Navigate to the _SSL_ section on the left. 

## SSL Settings
|Property|Description|
|--------|-----------|
|SSL Key repository|Key repository where all SSL certificates are stored for this queue manager|

# Client side