# Text Formatting
- The [current recommendation](https://docs.modernxmpp.org/client/protocol/?#formatting) is to implement [Message Styling (XEP-0393)](https://xmpp.org/extensions/xep-0393.html)since [XHTML-IM (XEP-0071)](https://xmpp.org/extensions/xep-0071.html) has been deprecated.
- Many implementations of XHTML-IM failed to properly sanitize the formatted payload, leading to security issues (particularly in web applications).

|                                                                                     | Common Mark<br>via XEP-0481 | XHTML-IM<br>XEP-0071 | Message Styling<br>XEP-0393 | Message Markup<br>XEP-0394 |
| ----------------------------------------------------------------------------------- | :-------------------------: | :------------------: | :-------------------------: | :------------------------: |
| **Formatting Features**                                                             |                             |                      |                             |                            |
| Basic Text Formatting<br>Bold/Italic/Strikethrough                                  |            ✅/✅/✅            |        ✅/✅/✅         |            ✅/✅/✅            |           ❌/✅/✅            |
| (Named) Links                                                                       |              ✅              |          ✅           |              ❌              |             ❌              |
| Block Quotes                                                                        |              ✅              |          ✅           |              ✅              |             ✅              |
| Lists<br>Ordered/Unordered                                                          |             ✅/✅             |         ✅/✅          |             ❌/❌             |          ❌/✅<br>           |
| Inline Code                                                                         |              ✅              |          ✅           |              ❌              |             ✅              |
| Code Blocks / with language                                                         |             ✅/✅             |         ✅/✅          |             ✅/❌             |            ✅/❌             |
| Nested Formatting, e.g. bold Text in Link                                           |              ✅              |          ✅           |              ✅              |             ❌              |
|                                                                                     |                             |                      |                             |                            |
| **Implementation Notes**                                                            |                             |                      |                             |                            |
| Unique content representation<br>(I.e. content is not duplicated in message stanza) |              ❌              |          ❌           |              ✅              |             ✅              |
| Widely supported                                                                    |              ❌              |          ❌           |              ✅              |             ❌              |
| Implementation Complexity                                                           |              ➕              |          ➕➕          |             ➕➕              |             ➕              |
| Security Considerations                                                             |              ➕              |          ➕➕          |              ➕              |             ➕              |
|                                                                                     |                             |                      |                             |                            |
| **Compatibility with other XEPs**                                                   |                             |                      |                             |                            |
| OMEMO 1 (XEP-0384)                                                                  |              ❌              |          ❌           |              ✅              |             ✅              |
| Message Replies (XEP-0461)                                                          |              ❌              |          ❌           |              ✅              |             ✅              |
| Mentions/References (XEP-0372, XEP-0452)                                            |     ⭕️<br>(in Fallback)     | ⭕️<br>(in Fallback)  |              ✅              |             ✅              |


# Threads

[Threads (XEP-0201)](https://xmpp.org/extensions/xep-0201.html) don't seem to be widely supported among Jabber clients. [Cheogram](https://cheogram.com) however does.

Here's the basic flow…

<img src="https://github.com/user-attachments/assets/3039cd08-f3c8-487c-9398-208d918e4943" width="200"/>
<img src="https://github.com/user-attachments/assets/19dc3981-3fb4-4442-848a-97627c5ea5b9" width="200"/>
<img src="https://github.com/user-attachments/assets/5352dff5-2309-4393-97ab-71f2570a86b3" width="200"/>

1. Before you write a message select an icon representing the Thread ID to the left from the textfield.
2. Send message.
3. Select "Show only this thread" from the context menu to only show the messages in the selected thread.
4. To reply to a message tap the message to select its corresponding icon/Thread ID.

This fits well with the specification, which doesn't specify a beginning or an end of a thread. A thread is merely an identifier by which a number of messages are strung together.

For Prose's use-case there are two problems with this:
1. Our users shouldn't think about creating a thread when they send a message. Instead a thread should be created automatically when a user replies to a message.
2. We want to present messages in a thread hierarchically, which requires that we know what the first message in a thread is. This however is impossible without loading all messages from MAM first.
