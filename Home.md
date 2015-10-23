# Welcome to the TEC-COMM wiki!

Here you'll find guides for all of the components and cool features of this app.  This wiki should serve as a supplement to code comments, since a lot of the time comments serve only to explain a particular algorithm or process and fail to represent the thought process behind entire frameworks and systems.  Here, I'll explain my thought process from the conception through the implementation of each module in the code.  Let's get started!

## The Connections Framework

### Abstract "Connection"
The core of this app is founded on the idea that transferring data should be a uniform process, regardless of the physical interface or software protocol that the data is being sent over.  In order to do this, I had to identify elements of the system that were common among all connections, and those that were unique to specific connection interfaces.  Essentially, the elements needed in any connection consist of:

* Data
* Actions

**Data** refers to any properties that must be known in order to establish a given connection.  This varies between different types of connections (e.g. Bluetooth from Tcp/Ip), but some properties are common to all connections, such as the labeled name.

**Actions** are processes that must be taken in order to utilize a connection.  I've identified four actions that are common among all connections regardless of their type, these being **Connect, Disconnect, Send, and Receive**.  Simple.  However, while we can conceptually see that these actions are similar, mechanically they are vastly different in their Android implementations.  To work around this, I created a system in which an abstract Connection class defines the method interface (as well as common data), which then gets subclassed by the unique implementations that handle the messy interactions with Android code.  The end result is a flow in which Connections need only be referenced by their subclass types *at their construction*.  After construction, every action we ever need to perform on a connection is represented in the superclass "Connection" itself, allowing us to do some powerful stuff like hold all established connections in a single generic List, without ever needing to cast down to regain functionality.