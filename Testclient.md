The testclient is independent from the FAF client and server. 

It mimics the FA client and game by using the ice-adapter for establishing a connection to N peers within a game.
Once connected to a peer it sends PING messages through the same channel as the game does.
[[https://github.com/FAForever/ice-adapter/blob/master/test/Testclient.png|alt=Testclient]]

First you need to make sure that `faf-ice-testclient.exe` is in the same folder as `faf-ice-adapter.exe` and that you are connected to the internet.
Now start the `faf-ice-testclient.exe` and make sure that "My ID:" (4) shows a username. "Textlabel" means you are not connected to the internet or can't reach the server at `fafsdp.erreich.bar:54321`.

You can now join a game by either hosting it (1) or join an existing game by selecting one (2).
If more than one players are connected, your peer should show up as a group box in the center.

Once you are connected to the peer, there should be address entries (5) and the measured connection time is shown (6). There's also some statistics on the ping (7).

For debugging, the testclient shows the gathered SDP from the peer (8), the log of the ICE-Adapter (9) and the log of the client (10).

May the ICE connection be with you!