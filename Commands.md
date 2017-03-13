## Overview

A running storage module uses [icecp-rpc](https://github.com/icecp/icecp/icecp-rpc) to allow users to execute persistence operations; these commands are made available on the channel `ndn:/intel/storage/command`. Optionally, a command sent to the storage module can request a response from the storage module, which  provides information about whether the command was successfully processed and depending on the command, potentially additional metadata.

Note: the `CommandAdapter` class is used for interaction with the storage module.  Each method takes in a `map<String, String>` of input parameters and proxies calls on to specialized command classes (e.g. `GetMessage`). This, however, is a deprecated style of RPC and will be replaced for a more compact approach in a future release.

## Commands

Below is a list of currently supported messages and corresponding responses. The examples are shown as the input parameters valid for the input map.  'Map<String, String>'


### start
This command instructs the storage module to start listening to a specific channel and store all messages published on that channel.

**Request map:**

    "listenChannel" -> "http://192.168.0.0/channel-to-start-recording"
    "maximumBufferingPeriodInSecond" -> 30

* `listenChannel` - channel to start recording messages on.
* `maximumBufferingPeriodInSecond` - the buffer period in second to hold to-be-uploaded data in the storage.


**Response format:**

    1234

* a long `sessionId` - Unique identifier associated with the start command. This identifier is used in subsequent commands to the storage module to access the data saved based on this command request.


### stop
This command instructs the storage module to stop listening to a specific channel, as identified by the session ID used to start listening to the channel. Any subsequent messages sent to the listen channel associated with the session ID will not be saved.

**Request map:**

    "sessionId" -> 1234

* `sessionId` - Unique identifier used to determine which channel to stop storing messages for.

**Response format:**

    1234

* the long `sessionId` of the stopped session


### size
This command returns the number of messages stored by the module for a particular session identifier.

**Request map:**

    "sessionId" -> "1234"

* `sessionId` - Unique identifier used to determine which channel to stop storing messages for.

**Response format:**

    42

* the number of messages stored by the module for this session identifier


### get
This command instructs the storage module to retrieve messages under a specific unique identifier and publish those messages on a specific channel. Messages will be published in the chronological order they were stored, oldest first. Note that this will not retrieve messages tagged `inactive`.

**input map:**

    "sessionId" -> "1234"
    "replayChannel" -> "http://192.168.0.0/channel-to-replay-messages-on"
    "limit" -> "10"
    "skip" -> "5"

* `sessionId` - Unique identifier indicating which messages should be published from the storage module.
* `replayChannel` - Channel to publish any found messages to.
* `limit` - (Optional) Limit the number of messages published by this amount. If no limit is provided, all messages associated with the session identifier will be published.
* `skip` - (Optional) Skip this number of messages associated with the session identifier before publishing. If no skip is provided, the storage module will start with the oldest message for the session identifier.

**Response format:**

    {
      "sessionId" : 1234,
      "messageCount" : 42
      "command" : {  
                    "@cmd" : "GET",  
                    "sessionId" : 1234,
                    "replayChannel" : "http://192.168.0.0/channel-to-replay-messages-on",
                    "limit": 10,
                    "skip" : 5      
                  }
    }
* `sessionId` - Unique identifier used to get the message count for. 
* `messageCount` - (Optional) Number of messages that were published to channel. If the command failed, this field may not be returned.
* `command` - Get command related to this response.


### getTimeSpan
Retrieve the minimum and maximum timestamps for the messages stored on a channel

**input map:**

    "queryChannel" -> "deap:/a/b/c"

* `queryChannel` - the channel to search on

**Response format:**

    [12345, 56789]

* a list of values; the first represents the minimum, the second the maximum


### rename
This command updates a unique session identifier with a new session identifier. this is similar to performing a STOP and START, and can be used to break a long running period of capturing and storing data for a channel into a series of sessions that can be individually managed through storage module commands.

**input map:**

    "sessionId" -> "1234"

* `sessionId` - Unique identifier used to determine which channel to stop storing messages for.

**Response format:**

    {
      "sessionId" : 1234,
      "newSessionId" : 5678,
      "command" : {  
                    "@cmd" : "RENAME",  
                    "sessionId" : 1234       
                  }
    }
* `sessionId` - Unique identifier used to get the message count for. 
* `newSessionId` - (Optional) The new session identifier that was created. All subsequent messages published on the channel from the original START command will now be stored under this new session identifier. If the command failed, this field is not returned.
* `command` - Rename command related to this response.

### queryBySessionId
This command returns all the sessions that are storing messages for an active session identifier.

**input map:**

    "sessionId" -> "1234"
    "onlyWithActiveMessages" -> "true" 

* `sessionId` - Unique active session identifier used to determine which channel query.
* `onlyWithActiveMessages` - (Optional) a boolean to indicate whether to get those sessions only with active messages; all sessions with empty active messages will not be included.

**Response format:**

    {
      "queryChannel" : "http://192.168.0.0/channel-to-get-sessions-for",
      "sessionIds" : [1234,5678],
      "command" : {  
                    "@cmd" : "QUERY",  
                    "queryChannel" : "http://192.168.0.0/channel-to-get-sessions-for"      
                  }
    }
* `queryChannel` - Channel that was used for the query.
* `sessionIds` - (Optional) An array of session identifiers associated with the `queryChannel` value. If the command failed, this field is not returned.
* `command` - Query command related to this response.

### queryByChannelName
This command returns all the sessions that are storing messages for a specific channel.

**input map:**

    "queryChannel" -> "http://192.168.0.0/channel-to-get-sessions-for"

* `queryChannel` - Channel to query on. All session identifiers associated with this channel will be returned.

**Response format:**

    {
      "queryChannel" : "http://192.168.0.0/channel-to-get-sessions-for",
      "sessionIds" : [1234,5678],
      "command" : {  
                    "@cmd" : "QUERY",  
                    "queryChannel" : "http://192.168.0.0/channel-to-get-sessions-for"          
                  }
    }
* `queryChannel` - Channel that was used for the query.
* `sessionIds` - (Optional) An array of session identifiers associated with the `queryChannel` value. If the command failed, this field is not returned.
* `command` - Query command related to this response.


### tag
Tag a set of messages with the specified tags

**Request map:**

    "ids" -> [1, 2, 3, 4]
    "tags" -> ["inactive", "dex"]

* `ids` - the set of message IDs to apply the tags to.
* `tags` - the set of tags to apply

**Response format:**

    4

* the number of tagged messages


### untag
Untag a set of messages

**Request map:**

    "ids" -> [1, 2, 3, 4]
    "tags" -> ["inactive", "dex"]

* `ids` - the set of message IDs to remove tags from.
* `tags` - the set of tags to remove 

**Response format:**

    4

* the number of untagged messages


### listTag
This command returns a list of tags under the specified channel URI.

**Request map:**

    "query" -> "http://192.168.0.0/channel-for-list-tag"

* `query` - input to query a list of tags, usually it is channel name. All tags associated with this query channel will be returned.

**Response format:**

    {
      "query" : "http://192.168.0.0/channel-for-list-tag",
      "tags" : ["DexSessionIds", "TapSessionIds"]
    }
* `query` - input to query a list of tags, usually it is channel name.
* `tags` - returned list of tags associated with this query channel.


### deleteSession
This command instructs the storage module to remove all stored messages associated with a session ID. All messages stored by the storage module will be removed. Any subsequent messages published on the channel associated with the session will be stored under the same session ID.

**Request map:**

    "sessionId" -> "1234"

* `sessionId` - Unique identifier used to determine which channel to stop storing messages for.

**Response format:**

    {
      "sessionId" : 1234,
      "command" : {  
                    "@cmd" : "DELETE",  
                    "sessionId" : 1234            
                  }
    }
* `sessionId` - Unique identifier used to delete data for.
* `command` - Delete command related to this response. 


### deleteMessagesByRange
Remove messages inside a range of IDs

**Request map:**

    "startMessageSeqNum" -> "1234"
    "endMessageSeqNum" -> "5678"

* `startMessageSeqNum` - the first ID to include in the range
* `endMessageSeqNum` - the last ID to include in the range

**Response format:**

    true

* a boolean indicating that the range delete was successful


### deleteByTag
Remove all messages that are tagged with the given tagsThis command instructs the storage module to remove all stored messages associated with a session ID. All messages stored by the storage module will be removed. Any subsequent messages published on the channel associated with the session will be stored under the same session ID.

**Request map:**

    "tags" -> ["inactive"]
    "before" -> 3600

* `tags` - the set of tags used for identifying the messages to remove
* `before` - the relative time (in seconds) from the current time to include for removal

E.g. the request above would remove all messages that are tagged as "inactive" and that were save more than an hour ago

**Response format:**

    42

* the number of messages removed


