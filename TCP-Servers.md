## TCP = Transmission Control Protocol

TCP is a network protocol that is used in the transmission of data over networks.
Protocol: "a set of rules that govern how the transmission of data is carried out so that everyone in the whole world, independent of the location, software or hardware used, does the thing the same way."

IP is an address and is used to forward data packets from source to destination.
TCP manages the reliability of the data transmissions. 
* For Example: you wouldn't want a sentence missing from an email, or letters out of order in a direct message. 

TCP and IP are the basic rules that define the internet. 

### Connection Oriented Protocol
"Meaning that a connection is established and maintained until the application programs at each end have finished exchanging messages."

#### What TCP does
* manages flow control
* determines how to break application data into packets that networks can deliver. 
* handles retransmission of packets that were dropped 
* keep track of packages that were delivered

"when a web server sends an HTML file to a client, it uses the HTTP protocol to do so. The HTTP program layer asks the TCP layer to set up the connection and send the file. The TCP stack divides the file into packets, numbers them and then forwards them individually to the IP layer for delivery."