The testclient is independent from the FAF client and server. 

It mimics the FA client and game by using the ice-adapter for establishing a connection to N peers within a game.
Once connected to a peer it sends PING messages (0.1s interval) through the same channel as the game does.
[[https://github.com/FAForever/ice-adapter/blob/master/testclient/Testclient.png|alt=Testclient]]

First you need to [download faf-ice-testclient.exe](https://github.com/FAForever/ice-adapter/releases/download/v4.0.0/faf-ice-testclient.exe) and [faf-ice-adapter.exe](https://github.com/FAForever/ice-adapter/releases/download/v4.0.0/faf-ice-adapter.exe) to the *same folder*.
Now make sure that you are connected to the internet before starting `faf-ice-testclient.exe`.

After starting `faf-ice-testclient.exe` make sure that "My ID:" (4) shows a username. "Textlabel" means you are not connected to the internet or can't reach the server at `fafsdp.erreich.bar:54321`.

You can now join a game by either hosting it (1) or join an existing game by selecting one (2).
If more than one players are connected, your peer should show up as a group box in the center.

Once you are connected to the peer, there should be address entries (5) and some statistics on the ping (7).
If everything goes well, the measured connection time is shown (6) and green highlighted. 

For debugging, the testclient shows the gathered SDP from the peer (8), the log of the ice-adapter (9) and the log of the client (10).

It's also possible to filter the ICE candidates, e.g. to only allow UDP relay for better TURN testing in LAN.