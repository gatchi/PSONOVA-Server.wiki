Blue Burst uses a modified [Blowfish](https://en.wikipedia.org/wiki/Blowfish_(cipher)) encryption scheme for incoming and outgoing packets.

Use
---
### Ship
Encryption is pseudo-started when a client connects.  Whenever a ship detects a new client, it sends a sort of welcome packet called [Packet03](http://sharnoth.com/psodevwiki/doku.php?id=net:messages), which contains the ship and client keys in plaintext.  The keys are generated with a random number generator from the [[mtwist]] library ([[mt_lrand]]).

It's not quite done yet, though.  In order to decrypt and encrypt future packets, the ship (and the client) must construct two special tables using the keys and a cipher.  This is done via the function [[pso_crypt_table_init_bb]].

Now that setup is done, it uses the functions [[encrypt_copy]] and [[decrypt_copy]] (and within those, [[pso_crypt_encrypt_bb]] and [[pso_crypt_decrypty_bb]] to handle packets whenever they come in or need to be sent out.  [[ShipProcessPacket]] and [[BlockProcessPacket]] are used for handling received & freshly decrypted client packets.