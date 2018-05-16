RetroSpy Server is builded to be Highly customizable and powerfull.

It's architecture consists of "Modules", they are Dynamic Libraries that contains each a GameSpy Server.


The Master Server (RetroSpy.exe), initialize the Sockets, connects to the Database, load the Configuration and Start the submodules.


Each module is a plugin that contains a GameSpy Server (PlayerSpy, QR, Voice2, ...). They are threads that are created and managed by the Master Server.

Each module starts it's own Server and have the ability to interact with the Database using Queries.


MariaDB Connector C is used to interact with the Database.

LibUV is used as Asyncrous Networking API.

Then, the Common library contains all the functions that are used across the modules or the Master Server.


Thanks to this, we could have one executable for one or more servers without clogging the desktop. We also avoid to create 100 connections to the database and 100 log files.