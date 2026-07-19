[[message.hpp (Learnigns)]] For all the Doubts 

```
#ifndef MESSAGE_HPP
#define MESSAGE_HPP

#include <cstdlib>
#include <cstring>
#include <cstdio>
#include <string>
#include <iostream>

/* 
header is of 4 bytes and maxBytes can be stored as 512 bytes
header stores the body length that is the current body length
data stores the header+bodyLength with maximum size of header+maxBytes

client attempts to send message:- It will encode header and put message into the data and send data
server gets the message, decodes the header, get the bodylength from the header and hence complete body
then server sends the message to all the clients connected to that room.
*/


class Message {
    public: 
        Message() : bodyLength_(0) {}
        
        enum {maxBytes = 512};
        enum {header = 4};

        Message(std::string message){
            bodyLength_ = getNewBodyLength(message.size());
            encodeHeader();
            std::memcpy(data + header, message.c_str(), bodyLength_);
        };

        void printMessage(){
            std::string message = getData();
            std::cout<<"Message recieved: "<<message<<std::endl;
        }

        std::string getData(){
            int length = header + bodyLength_;
            std::string result(data, length);
            return result;
        }

        std::string getBody(){
            std::string dataStr = getData();
            std::string result = dataStr.substr(header, bodyLength_);
            return result;
        }

        size_t getNewBodyLength(size_t newLength){
            if(newLength > maxBytes){
                return maxBytes;
            }
            return newLength;
        }

        void encodeHeader(){
            char new_header[header+1] = "";
            sprintf(new_header, "%4d", static_cast<int>(bodyLength_));
            memcpy(data, new_header, header);
        }
        
       bool decodeHeader(){
            char new_header[header+1] = "";
            strncpy(new_header, data, header);
            new_header[header] = '\0';
            int headerValue = atoi(new_header);
            if(headerValue > maxBytes){
                bodyLength_ = 0;
                return false;
            }
            bodyLength_ = headerValue;
            return true;
        }

        size_t getBodyLength(){
            return bodyLength_;
        }

    private: 
        char data[header+maxBytes];
        size_t bodyLength_;
};

#endif MESSAGE_HPP
```

Flow ->
- Max length of data stored in the message is 512 bytes.
- Header length is 4 bytes

-         Message(std::string message){
            bodyLength_ = getNewBodyLength(message.size());
            encodeHeader();
            std::memcpy(data + header, message.c_str(), bodyLength_);
        };

		
	This basically is a typecaster .
	Used to convert the raw message received to our message format . 

- encodeHeader() -> We will encode header to all these 4 digits .
- We will use the message , encode the header , and store that header in the data itself and we don't have to return 

- char new_header[header+1] = "";  
		So here we are just making a placeholder that is maximum 4 bytes of 4 characters and plus 1 because the null termination is also there. 
- sprintf(new_header, "%4d", static_cast<int>(bodyLength_));
		sprintf is used to copy data into new_header . 
		static_cast<int>(bodyLength_) used for conversion can run without it also , it is just a check . {Didnt get it}  
			So basically what sprintf is doing is that if there are not 4 digits for the header then embed in the prefix that many 0s as required and so on .

	- For memcpy we #include<string.h> or <cstring>
	- We want to copy the new header in the data 



![[Pasted image 20260518223051.png]]


![[Pasted image 20260519103858.png]]

SO basically we convert the message to string and only keep data till the bodyLength , 
To further optimise it we could use dynamic data allocation using vectors .

Then we have the Getter Setter ->

![[Pasted image 20260519104131.png]]

So these are basically for users some top of the methods that they can use out of the box.
The Getdata() is to get the whole data AND 
the getBody() is to get the body -> from header till body length it returns .

So basically till now ->
Whenever we are encoding header or encode header so whenever the client is sending message to the server we are encoding the message into our protocol . So whenever we are sending message it's fine right , it's fine . 
SO now our server is able to understand our message but whenever we are sending this message back to our client message Queue , we have to make sure that we are sending the raw data back .
So we need to Decode the header too right ? Hence used DecodeHeader() function . We could have also used advanced encoding but we didnt use that . 
new_header[header] = '\0' did it because the 4th character is the null character
int headervalue is used to remove the prefix 0s if any 

![[Pasted image 20260519110151.png]]
if headerValue more than max byte storage then return false , we dont what to send that data further else store the value in the body length and return true.