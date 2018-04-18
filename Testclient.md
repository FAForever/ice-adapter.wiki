The testclient is independent from the FAF client and server. 

It mimics the FA client and game by using the ice-adapter for establishing a connection to N peers within a game.
Once connected to a peer it sends PING messages (0.1s interval) through the same channel as the game does.
[[https://github.com/FAForever/ice-adapter/blob/master/legacy_testclient/Testclient.png|alt=Testclient]]

##Usage
1. [Download the archive](https://github.com/FAForever/ice-adapter/releases/download/v5.1.2/faf-ice-adapter.zip), extract and run `faf-ice-testclient.exe`
2. Enter your login name [1] and click Connect [2] to connect to the server. Once connected you see your assigned login at [4].
3. Click start [5] to start the ice-adapter
4. Now you can either host a game [6] or join a game by clicking on the hosts name in the list [8].
5. Once joined, all peers in the list [11] should become connected/completed with a green color in the Connection column and a ping.

##Reference
* [7] Makes you leave a game
* [9] Lets you save the log files, in case a developer requests them
* [10] Lets you filter candidates from your peers. Only checked types will be forwarded to the local ice-adapter.
* [12] The details page shows the selected candidate, the final chosen connection.
* [13] Shows you a list off all candidates you received for the selected peer. If some are filtered [10], they're highlighted red