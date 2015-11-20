# InstaMsg JavaScript Client

###  Description
This is a reference guide for InstaMsg IoT messaging cloud service.
InstaMsg IoT messaging cloud service provided pub-sub based massaging and one-2-one (Client to Client) messaging. See the below [examples](#examples) for more descriptions about pub-sub and one-2-one messaging. But before continue to examples, you must have an InstaMsg account. If you don't have please [create an Instamsg account](https://platform.instamsg.io/signup) and create 2 clients using below [steps](#create-an-instamsg-account--get-api-keys).
***

### Create an InstaMsg account & get API Keys

Follow these steps to create InstaMsg clients:
* [Create an Instamsg account](https://platform.instamsg.io/signup) if you don't have.
* Login to your InstaMsg account and create an app.
* Create a tenant for your app.
* Create two clients for the tenant, and note down your client id and auth token for both.

For more help to create account and clients.[Visit](https://docs.google.com/document/d/1Xqg0x25X1Nn_TkuZ90ZCQuBAOq75qIvZyntXyqz1JaA/edit?usp=sharing) and continue with step 1 in doc.

###  Include the Instamsg Client library
`<script src="//platform.instamsg.io/beta/instamsg.min.js"></script>`
### Get a new Instamsg instance
````javascript
var instaMsg = instamsg.InstaMsg(client_id,client_auth_token,
connectHandler,disConnectHandler, oneToOneMessageHandler,options)
                           
````
where `connectHandler` is callback for connection <br/>
       `disConnectHandler` is callback for disconnection <br/>
       `oneToOneMessageHandler` is handler for messages published to <client_id> topic <br/>
      `options` is a hash which can contain:<br/>
       _enableSocket_ = true if Web-Socket is enabled default false <br/>
       _enableSsl_ =    true if ssl is enabled default true <br/>
       _keepAliveTimer_ = 1000  time to keep request alive in milliseconds.

**instaMsg.close() :** to close instaMsg connection.

### Subscribe to a topic

````javascript
instaMsg.subscribe(topic,qos,msgHandler,resultHandler,timeout)
````
`msgHandler` is a callback, when InstaMsg client will receive a message on this _topic_ this `msgHandler` will call with message passed as parameter. <br/>
`resultHandler` is a callback for result of subscribe request, it will call with [result](https://github.com/InstaMsg/instamsg-js/wiki#result) passed as parameter.

### Unsubscribe from a topic
````javascript
instaMsg.unsubscribe(topic,resultHandler)
````
`resultHandler` is a callback for result of subscribe request, it will call with [result](https://github.com/InstaMsg/instamsg-js/wiki#result) passed as parameter.

### Publish to a topic
````javascript
instaMsg.publish(topic,message,qos,dup,resultHandler,timeout)
````
`resultHandler` is a callback for result of subscribe request, it will call with [result](https://github.com/InstaMsg/instamsg-js/wiki#result) passed as parameter.

### OneToOne Message to a client
````javascript
instaMsg.send(recipient_client_id, message, qos, replyHandler, resultHandler, timeout)
````
`replyHandler` is a callback for message reply, it will call when reply of message is received with message  passed as parameter.
`resultHandler` is a callback for result of subscribe request, it will call with [result](https://github.com/InstaMsg/instamsg-js/wiki#result) passed as parameter.
***

# Examples

## Result
`resultHandler` will return result object, result object contains 4 methods.<br/>
* **result.failed() :**   return true if request not successfully completed. <br/>
* **result.cause()  :**     return cause of failure. <br/>
* **result.succeeded() :**  return true if request successfully completed. <br/>
* **result.result() :**     return result of request. <br/>