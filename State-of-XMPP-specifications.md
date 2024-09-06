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


