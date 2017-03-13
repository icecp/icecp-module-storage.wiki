The Storage Module is a component that can be used to persist messages published on a channel to disk. These messages can be retrieved at a later date by any module in the system. The storage module API is exposed using deap-rpc on the channel `ndn:/intel/storage/command` (see _Commands_ for more details).

#### Messages

The storage module stores messages on a per-channel basis. See the _Commands_ for how to start listening for messages on a channel. Each message received and stored by the module will receive a unique, incrementing ID; note that this is a change from previous versions, where the message ID was a hash of the message content (and thus non-incrementing) and multiple messages with the saved content would only be saved once--now each message received will be stored with its own ID.

#### Sessions

The storage module still supports a legacy mode of operation where all messages received on a channel are stored by session. Every time the storage module receives a command to start storing messages on a specific channel, a unique **_session ID_** will be generated that can be used in future calls to the Storage Module to retrieve the information. Any module that has a valid session ID can retrieve data from the Storage Module. There is no concept of "ownership" of the data by a specific module that created the data. 

The schema (in the OrientDB implementation) looks like: 

![Session Schema](https://github.intel.com/raw/iSPA/deap-module-storage/master/doc/sessions.png)

#### Tags

A new abstraction was added after sessions proved too specific for organizing messages in the storage module. Messages using the tagging API are tagged with string values; by default, every message is tagged with its session number and channel name as it is saved in the database. These tag values (e.g. "a" or "inactive" or "deap:/a/b/c") can be used for group actions (e.g. delete) on messages. Eventually tagging will replace sessions but currently they co-exist for backwards compatibility. 

The schema (in the OrientDB implementation) looks like: 

![Tagging Schema](https://github.intel.com/raw/iSPA/deap-module-storage/master/doc/tagging.png)