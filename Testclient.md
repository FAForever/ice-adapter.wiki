The testclient is independent from the FAF client and server. 

It mimics the FA client and game by using the ice-adapter for establishing a connection to N peers within a game.
Once connected to a peer it sends PING messages through the same channel as the game does.
[[https://github.com/FAForever/ice-adapter/blob/master/test/Testclient.png|alt=Testclient]]

First you need to make sure that `faf-ice-testclient.exe` is in the same folder as `faf-ice-adapter.exe` and that you are connected to the internet.
Now start the `faf-ice-testclient.exe` and make sure that "My ID:" (4) shows a username. "Textlabel" means you are not connected to the internet or can't reach the server at `fafsdp.erreich.bar:54321`.

You can now join a game by either hosting it (1)