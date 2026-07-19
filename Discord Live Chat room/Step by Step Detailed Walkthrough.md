Protocol -> A set of rules defined for communication between 2 parties. 
	eg -> HTTP
		It has bunch of rules like it should have a version , connection alive , 
		it should have some bits , it should have encryption in all the bits , 
		 and many other kinds of rules.

Now we are drawing the HLD of server when a client joins . Refer diagram on eraser

A server is basically the chatroom here in this context 
Whenever a client request comes , we create a session for that client (in the server i guess) .
We have a room inside the server , even when no client is connected there . 
Every client will have its own session and every session of that client will have its own message queue.
Whenever client will send message it will come in its own Message_queue but a more refined way to do it is to accept the incoming messages ,
so how we are doing that is ->
So whenever a client sends a message we directly send the message to the room queue , now this room queue is a global queue for everyone 

Now each room has a set called ParticipantSet :{p1 , p2} which has all the participants participating in this room . 
Now we create a Generic participant class , now since each participant creates a session so we also building a session class. Session is a subclass of participant having message_QUeue etc . 

#### The High Level View till now->
The client will be passing message to the server , it will pass that message to the room , which this client is a part of {reffering to the participant set} .

Suppose we have 3 clients that have to send messages to each other like eg the are sending it in a group so they dont need to get a notification themself when they send it . 
eg if c1 , c2 , c3 are there if c2 send a message only c1 and c3 should get them .

So , 
The client has a message queue that is for the incoming messages by other clients , and the server has a messageQueue which has the incoming messages to  the server . 

#### Queue based functionality used so that if alot of messages are accumulated they stay in the order and none gets lost . 

## Progress of the design structure till now .

![[Pasted image 20260517142742.png]]


# Overview Final Phase ->

Sockets -> They are kind of an api provided by the Operating system that are used to send or receive data over the network . 
Read more on it . 
So the client is connected to the server via a socket .

We will create our own custom protocol , for handling messages , it is a very simple one. 
This is a "Message" Protocol->
![[Pasted image 20260517172855.png]]

So here the "Message" has a body_length and a header .
It is a protocol that we have tried to create . 
This was also done that when server receives the message , it knows how to get the message length and the header , to check weather it's a valid message or not .

ANOTHER USE CASE EG->

Suppose in the future we don't want messages in the server with special characters then ->
we can create a function with validation check to receive messages .


# Now the building starts->

Now we first build , we will first write the "message.hpp"
[[Questions i came across while building with ans]] 


### Building Message portion

Since acc. to diagram we have a header limit , maximum length = 4 , So basically we are considering one character is equal to one byte 

