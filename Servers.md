Overview
--------
The servers (patch_server, login_server, ship_server) serve client connections that may either be player clients or one of the other servers.  Tethealla is written for Windows, and therefore uses the Winsock2 library for networking, and uses select() for managing multiple connections.

Teth has default ports, all of which are connfigurable via ini files (except ship listen port, which is a #define in PSONOVA):

- Patch server
  - PATCH port: 11000
  - DATA port: 11001
- Login server
  - LOGIN port: 12000
  - CHARACTER port: 12001
  - ship listen port: 3455
- Ship server
  - SHIP port: 5278
  - DATA port: 5279+

[add diagram here]