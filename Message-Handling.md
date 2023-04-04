### Introduction
This article examines the key aspects of message handling in Prose. It covers structures for caching and reducing received messages, addresses idempotency concerns, and discusses disconnect and reconnect scenarios. Additionally, the article elaborates on the roles of various XMPP Extension Protocols (XEPs).

### Message Structure and Payload Handling
The `MessageLike` struct represents generic XMPP messages and is essential for efficiently managing diverse message components within the XMPP protocol. XMPP, with its highly extensible nature, treats communication elements like retractions, reactions, corrections, and delivery receipts as messages alike. The `MessageLike` structure contains the following fields:

1. `id`: The unique identifier (UUID) for the message
2. `from`: The sender’s JID (Jabber ID)
3. `timestamp`: The timestamp when the message was sent
4. `payload`: The message contents
5. `is_first_message`: Signals if this message is the first message in the chat (see "First message marker…" below)

The `Payload` enum handles various message components, including:

1. `Correction`: Correction of a previous message with a new message (XEP-0308: Last Message Correction)
2. `DeliveryReceipt`: Receipt sent by a recipient acknowledging delivery of a message (XEP-0184: Message Delivery Receipts)
3. `Message`: A standard text message
4. `Reaction`: Emoji reactions to a message (XEP-0444 Message Reactions)
5. `Retraction`: A request to remove a previously sent message from the recipient’s client (XEP-0424: Message Retraction)

```rust
pub struct MessageLike {
  id: message::Id,
  from: Jid,
  timestamp: DateTime<Utc>,
  payload: Payload,
  is_first_message: boolean
}  
  
pub enum Payload {  
  Correction(message::Id, String),  
  DeliveryReceipt(message::Id),  
  Message(String),  
  Reaction(message::Id, Vec<Reaction>),  
  Retraction(message::Id),  
}
```

### Reducing Partial `MessageLike` Objects
The partial `MessageLike` objects are reduced into a more straightforward `Message` struct, composed of the following fields:

1. `id`: The unique identifier (UUID) for the message
2. `from`: The sender’s JID
3. `body`: The main content of the message
4. `timestamp`: The timestamp when the message was sent
5. `is_read`: A boolean indicating whether the message has been read or not
6. `is_edited`: A boolean indicating if the message has been edited
7. `reactions`: A list of emoji reactions to the message

```rust
pub struct Message {
  pub id: MessageId,
  pub from: BareJid,
  pub body: String,
  pub timestamp: DateTime<Utc>,
  pub is_read: bool,
  pub is_edited: bool,
  pub reactions: Vec<Reaction>,
}
```

### Handling Idempotency
To ensure idempotency and avoid inconsistencies, save the `MessageLike` objects separately. This approach guarantees that individual components of a message are not altered, duplicated, or lost through multiple transmissions.

### Managing Connectivity Scenarios
When the app is open and experiences a reconnection to the server (possibly due to poor internet), we depend solely on the messages sent by the server. During this process, the server transmits any missed messages with a `delay` stanza, as outlined in XEP-0203 (Delayed Delivery). However, if the app is closed and then reopened, we will actively retrieve the messages ourselves using Message Archive Management (MAM), in accordance with XEP-0313.

### Potential Challenges with Continuous App Usage
For users who leave their devices and apps running continuously, the server’s caching capabilities might be insufficient to cover the entire duration of app usage. This situation can lead to potential message handling issues. (How far back does the server send missed messages?)

### Cache Management, Message Conversion, and First Message Marker
In Prose, messages are loaded incrementally from the MAM, prompted by UI actions like displaying a chat for the first time or scrolling up to view older messages. The server returns messages containing a `forwarded` XML node with a delay and the actual message content, which is then converted into the `MessageLike` struct. When the UI requests messages older than a specific ID, the client checks its cache for relevant messages. If older messages are found, a server roundtrip is unnecessary, and the cached messages are displayed. However, if older messages are not present in the cache, it can mean two things: either older messages were never loaded, or the client has already reached the first message in the chat. A marker indicating the first message in a chat, incorporated into the `MessageLike` struct, allows efficient determination of whether a requested page is in the cache or needs to be fetched from the server.

### Handling Modification Conflicts
During the retrieval of an older page of messages, newer messages may have modified some of the messages. For example, a user adds a reaction to an older message. To address this scenario, the client should search its cache and fetch any message related to the IDs of the messages retrieved from the MAM. These fetched messages can then be reduced into the `Message` struct, ensuring accurate incorporation of the most recent modifications.