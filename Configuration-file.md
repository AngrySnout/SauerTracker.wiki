The main configuration file is tracker.json. A sample config file is provided as tracker.default.cfg. The file contains the following properties:

* **debug**: boolean. If set to 'false', the tracker will try to not crash in case of an error. Default: _true_.
* **pollingInterval**: number. How often should empty servers be polled, in seconds. Default: _10_.
* **extInfoPollingInt**: number. How often servers with players should be polled, in seconds. Default: _5_.
* **endGamePollingInt**: number. How often servers with players approaching intermission should be polled, in seconds. Default: _2_.
* **masterPollingInt**: number. How often to update the server list, in seconds. Default: _600_.
* **savePlayersInt**: number. How often to flush players to the database, in seconds. Default: _600_.
* **cachePurgeInt**: number. How often to clear all invalid cache, in seconds. Default: _1800_.
* **master**: object. Contains options for polling the master server. Properties:
    - **update**: boolean. Whether to update the server list from the master server. Default: _true_.
    - **name**: string. Master server host name. Default: _"sauerbraten.org"_.
    - **port**: number. Master server port. Default: _28787_.
* **irc**: object. Contains options for the IRC bot. Properties:
    - **server**: string. The IRC server's host name. Set to null to disable the bot. Default: _"irc.gamesurge.net"_.
    - **port**: number. IRC server port. Default: _6667_.
    - **nick**: string. The bot's nick. Default: _"MyTracker"_.
    - **chan**: string. The IRC channel to join. Default: _"#mychannel"_.
    - **autoReconnect**: number. How long to wait before attempting to reconnect to IRC when disconnected, in milliseconds. Default: _15000_.
    - **prefix**: string. Prefix of the commands the bot should respond to. Default: _"."_.
* **serverPort**: number. HTTP server port. Default: _80_.
* **secureServerPort**: number. HTTPS server port. Default: _443_.
* **baseElo**: number. Elo of new players. Default: _1200_.
* **database**: object. Contains options for Knex. Properties:
    - **client**: string. Type of the database. This is a legacy option, where SQLite was supported, but for now should always be "pg". Default: _"pg"_.
    - **connection**: string. The database connection string. Default: _"postgres://user:password@server/database"_.
    - **searchPath**: string. Defalt: _"knex,public"_.

The tracker supports SSL. At start up it will look for _ssl/key.pem_, _ssl/cert.pem_, and _ssl/ca.pem_. If they are found, they will loaded and SSL will be enabled. Otherwise, it will be disabled and the server will only listen to _serverPort_.