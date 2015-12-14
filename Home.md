
***
# Purpose

This page lists down the steps to run the IOT-Hello-World scenario, using the IOT-platform called InstaMsg.   
In particular, we will use the following two apps ::

* **publisher**, which publishes MQTT-messages on a topic.
* **subscriber**, which subscribes on the same topic, and receives the messages whenever **publisher** publishes MQTT-messages on that topic.

Following is the flowchart-schematic of the message-flow we intend to setup ::      
[New Device Pairing With InstaMsg Server](https://docs.google.com/drawings/d/1Ehwksk9mFYBh5DIeLU3mWNY3z6SZ2JpSqkIOtwilXsA/edit?usp=sharing)


# Steps



##1)
Create the two clients (one each for **publisher** and **subscriber** app), as per ::    

[Provisioning Device On InstaMsg-Server](https://docs.google.com/document/d/1Xqg0x25X1Nn_TkuZ90ZCQuBAOq75qIvZyntXyqz1JaA/edit?usp=sharing)     

Please remember to specifiy the following, while provisioning the client-devices ::

* Client-1 (to be used for **subscriber**) must have *listener_topic* as one of the Sub-topics.
* Client-2 (to be used for **publisher**)  must have *listener_topic* as one of the Pub-topics.

Let's say, after provisioning, following client-ids/passwords combinations are present ::

* Client-1 ==> d0f52040-a890-11e4-bf6e-404014d5dd81/any-password-1
* Client-2 ==> 2ebb9430-aa9d-11e4-a4c6-404014d5dd81/any-password-2


##2)
Clone the repository

`git clone https://github.com/InstaMsg/instamsg-js.git`  
`cd instamsg-js/examples/pub-sub`



##3)
Open **subscriber/subscriber.js**, and change the first 3 lines to

`var clientId = 'd0f52040-a890-11e4-bf6e-404014d5dd81';`   
`var clientAuthToken = 'any-password-1';`    
`var topic = 'listener_topic';` 

##4)
Open **subscriber/index.html** in a browser.
Following page should be rendered :<br/><br/>

**![](https://6a7cffd1a302fb797d37-6602ad2a572248d2c09bffcd69af7d78.ssl.cf2.rackcdn.com/1.png)**


##5)
Open **publisher/publisher.js**, and change the first 3 lines to

`var clientId = '2ebb9430-aa9d-11e4-a4c6-404014d5dd81';`   
`var clientAuthToken = 'any-password-2';`    
`var topic = 'listener_topic';`  


##6)
Open **publisher/index.html** in another tab in a browser.
This page should start showing successful sending of messages as per<br/><br/> **![](https://6a7cffd1a302fb797d37-6602ad2a572248d2c09bffcd69af7d78.ssl.cf2.rackcdn.com/3.png)**, and the subscriber-page should start showing the received messages, as per <br/><br/>**![](https://6a7cffd1a302fb797d37-6602ad2a572248d2c09bffcd69af7d78.ssl.cf2.rackcdn.com/2.png)**


# API's

### Get a new Instamsg instance
````javascript
var instaMsg = instamsg.InstaMsg(client_id,client_auth_token,
connectHandler,disConnectHandler, oneToOneMessageHandler,options)
                           
````
where `connectHandler` is callback for connection <br/>
       `disConnectHandler` is callback for disconnection <br/>
       `oneToOneMessageHandler` is handler for messages published to <client_id> topic <br/>
      `options` is a hash which can contain:<br/>
       enableSocket = true if Web-Socket is enabled default false <br/>
       enableSsl =    true if ssl is enabled default true <br/>
       keepAliveTimer = 1000  time to keep request alive in milliseconds.

### Close the instamsg connection

**instaMsg.close() :** to close connection.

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

## Result
`resultHandler` will return result object, result object contains 4 methods.<br/>
* **result.failed() :**   return true if request not successfully completed. <br/>
* **result.cause()  :**     return cause of failure. <br/>
* **result.succeeded() :**  return true if request successfully completed. <br/>
* **result.result() :**     return result of request. <br/>