```
#include <iostream>

#ifndef CHATROOM_HPP
#define CHATROOM_HPP

#include "message.hpp"
#include <deque>
#include <set>
#include <memory>
#include <sys/socket.h>
#include <unistd.h>
#include <iostream>
#include <boost/asio.hpp>

using boost::asio::ip::tcp;

class Participant {
    public: 
        virtual void deliver(Message& message) = 0;
        virtual void write(Message &message) = 0;
        virtual ~Participant() = default;
};

typedef std::shared_ptr<Participant> ParticipantPointer;

class Room{
    public:
        void join(ParticipantPointer participant);
        void leave(ParticipantPointer participant);
        void deliver(ParticipantPointer participantPointer, Message &message);
    private:
        std::deque<Message> messageQueue;
        enum {maxParticipants = 100};
        std::set<ParticipantPointer> participants;
};

class Session: public Participant, public std::enable_shared_from_this<Session>{
    public:
        Session(tcp::socket s, Room &room);
        void start();
        void deliver(Message& message);
        void write(Message &message);
        void async_read();
        void async_write(std::string messageBody, size_t messageLength);
    private:
        tcp::socket clientSocket;
        boost::asio::streambuf buffer;
        Room& room;
        std::deque<Message> messageQueue; 
};

#endif CHATROOM_HPP
```

- using boost::asio::ip::tcp;
	So what happens is that we have class tcp in my boost library in one package that is tcp.hpp and lets suppose we have one more class tcp but not in IP . So basically what happens is that u have a boost package into that u have a asio folder into that u have IP folder some base file of IP and into that u have TCP . 
	So what happens is that suppose i didnt define any tcp or lets say we didnt define any namespace so what will happen is lets suppose in this boost library we have one class called tcp and i have another class called tcp again in other file so how to distinguish that ->
	SO IT IS DISTINGUISHED BY -> this tcp class is included into the ip namespace ,
	namespace is nothingbut an identifier that distuinguishes between different classes which might have same name issues . Hence the nesting 
	![[Pasted image 20260519115119.png]]

- Power of namespace is that , for eg ->
  ![[Pasted image 20260519115216.png]]
- So above for using chatRoom we need to use namespace chat to use it , otherwise anyone can use class chatRoom .

- ![[Pasted image 20260519121612.png]]
- So when a client is coming it will have its own session and session is nothing but a Participant itself . And the session will be a shared pointer . 
- A shared pointer is a "good pointer" to use whenever u want to 