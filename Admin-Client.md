This is a new feature of PSONOVA.  It's a mock client that can be used via terminal to do admin stuff like sending commands (announcements, updatelocalgms).  That way you don't have to boot-up the full client.  In the future, it may also have diagnostic features.

In order to understand this client, you need to understand the process in which ship and client relate ("client" referring to the Admin Client).

Client Perspective
------------------
- Initiate connection to the ship
- Wait for the ok
- Initiate connection to a block
- Wait for the ok
- Send packets

Ship Perspective
----------------
- Check for new ship connection requests and process such a connection if it exists
- Check on clients
- If theres activity from the client, check to see if its legit
- If legit, read header of packet
- If header is legit, read rest of packet
- Break if packet was received too recently (i think, some sort of DDOS protection)
- Hand off packet to either ShipProcessPacket or BlockProcessPacket depending on where client is hanging out

Client Procedure
----------------
The client makes a socket and connects to the ship with it.  On success, it receives a "start encryption packet" also known as Packet03 (see [link](http://sharnoth.com/psodevwiki/doku.php?id=net:messages) for a list of packets).

Ship Procedure
--------------
The ship connects to the client.  It sees that its not in a block and therefore new, and initializes the connection, followed by starting encryption.  During the encryption start procedure, it prepares a Packet03 to send to the client, and sets the crypt_on flag, the sendCheck flag for Packet03, and the current time in the connected, response, and savetime fields of the connection.