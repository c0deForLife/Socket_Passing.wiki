# **Report on passing socket between different process**


**Problem Statement:**
Implement two client programs and a server program. One of the client programs will connect to the server and exchange messages (i.e., some arbitrary sets of bytes). Then the client program will pass the socket object to the other client program using any technique of your choice. The other client program will use the passed socket to send an arbitrary message to the server and the server will respond to the client.



**Initial Investigation:**
To solve the problem I needed an architecture for the application. Once the basic fundamentals was set we can go ahead with the implementation using any programming language. The architecture of the application is something like this,
A servers opens a socket and keeps listening to accept the connection from clients. Similarly, Client2 will also open a socket and keep listening to accept the connection from clients. Now, Client1 creates a socket object and opens a connection with the Server and sends some arbitrary bytes (some message like "Hello!"). Now, Client1 opens another connection with Client2(which is also acting as a server process). Client1 sends this socket created for server to Client2 and closes both the connection. At Client2, we receive the socket object and as the connection is active we will send some arbitrary bytes (some other message like "Hey There!"). The server receives the message from the same connection from two different clients and displays them on the console.



**Experimenting using Java**
Java supports client/server architecture so I was able to create all the three components of the architecture. Following were a few approaches that were attempted and corresponding issues that were faced:

 >>	**Approach1**:  Serializing the socket object to pass it through ObjectOutputStream:

	I discovered that the socket object is not serializable because of which an attempt to serialize an object threw NotSerializableException as shown below:
 
	Thus, it was encountered that socket objects are not serializable and that we need someother way to save and transmit these object.

 >>	**Approach2**: Creating your own readObject and writeObject method:
If an object or a class is not serializable then Java provides a way to serialize it. We can implement serializable interface and/or create your own readObject and writeObject method. Thus, we can define our own way of serializing the objects for which we need to save state.
I created a class called "SocketWrapper" which had a Socket object as an instance variable. This class implemented the java.io.Serializable class and also I overridded the 2 methods readObject() and writeObject().
On executing the above code, we get following exception at Client2 and same exception as approach1 at Client1
 

This was because although we have created our own readObject() and writeObject() method but internally it looks for the methods declared by Java. For socket class, it is unable to find these methods and thus, throws an exception.

**Experimenting using C#:**
C# also doesn't allow serialization of socket objects. However, C# provides method called DuplicateAndClose(). This method returns SocketInformation object which contains the information needed at the other end to re-create the same socket object and continue using the same connection created at one end.
This method takes processId of the target process. So, the socket information gets bounded to a process and no other process can access the socket object created for a process.

So I used this method, which returns SocketInformation object. I will pass ProtocolInformation which is byte array to the Client2. Client receives this byte array of and sets it to SocketInformation object which is further used to recreat the Socket object. This socket object is already connected to the live connection and Client2 can start sending messages to Server. 

From the server's point of view, it is receiving the messages from the same connection. Thus, server is not aware of who is sending the data to it. It accepts the connection from Client1 and then keep receiving the data until it receives a string "<EOF>". Once this string is received, it will disconnect and starts listening for accepting the new connections.
 


Thus, using Java we do not have a way to send the socket directly. Moreover, Java doesn't provide any method to duplicate the socket or any form of socket object.

Similar to SocketInformation class, C provides 'file descriptor' which acts like a meta data to re-create the same connection on the other end. However, I have not researched on it in detail.

**Conclusion**: Like any other object, socket cannot be serialized for saving or transmitting.
