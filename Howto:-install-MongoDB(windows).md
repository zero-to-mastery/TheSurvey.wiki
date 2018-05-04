### MongoDB installation step-by-step

There are many different approaches to install and run mongodb server on your computer, you can look them up [here](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-windows/). Following instructions below, we are going to install MongoDB and register it as a service to be run automatically at start-up.

(Windows version)
1. Download mongodb Community Server from [the official source](https://www.mongodb.com/download-center#community). 
2. Launch the installer and click through it. At some point you will be asked if you want to install MongoDB Compass - this is a standard GUI to MongoDB. You don't have to, but i recommend you install either this or some other GUI.
3. Create directories *C:\data*, *C:\data\db* and *C:\data\log*
4. Create a file named *mongod.cfg* in *C:\Program Files\MongoDB\Server\3.6* (adjust as needed if you installed Mongo somewhere else). The content of the file is:
```
systemLog:
   destination: file
   path: c:\data\log\mongod.log
storage:
   dbPath: c:\data\db 
```
5. After installation, open windows console in **administrator mode**. Type following command:
> sc.exe create MongoDB binPath= "\\"C:\Program Files\MongoDB\Server\3.6\bin\mongod.exe\\" --service --config=\\"C:\Program Files\MongoDB\Server\3.6\mongod.cfg\\"" DisplayName= "MongoDB" start= "auto"

Be careful when typing this, *sc* expects spaces after each "=" character (except the `--config=` one, as this one is for mongod.exe itself)

Following message should appear in the command line:
> [SC] CreateService SUCCESS

6. Restart your computer, or run `net start MongoDB`. 
7. To verify status of MongoDB service you can check it with `sc query MongoDB`
 or you can look for MongoDB's logs in *C:\data\log*. The log should contain the line
 > [initandlisten] waiting for connections on port 27017

If you have installed GUI(MongoDB Compass or something else) you can use it now to connect to the database server on *localhost:27017*
