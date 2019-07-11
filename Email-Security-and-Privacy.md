#### [Java Mail API](https://github.com/Yash-777/LearnJava/wiki/Java-Mail-API)

The JavaMail API provides a platform-independent and protocol-independent framework for sending and receiving mails. The JavaMail API is available as an optional package for use with the Java SE platform and is also included in the Java EE platform. By using JavaMail API we can send, receive, delete, manage the emails.

Following are some of the protocols supported in JavaMail API:

> **SMTP, POP**, IMAP, MIME, NNTP

This release supports the following Internet standard mail protocols:

 * IMAP - a message Store protocol, for reading messages from a server
 * POP3 - a message Store protocol, for reading messages from a server
 * SMTP - a message Transport protocol, for sending messages to a server

The following table lists the names of the supported protocols (as used
in the [JavaMail API](https://www.oracle.com/technetwork/java/javamail145readme-1562609.html)) and their capabilities:

| Protocol<br />Name |  Store or<br />Transport? | Uses SSL? | Supports<br />STARTTLS? |
| :--: | :-- | :-- | :-- |
| imap | Store | No | Yes |
| imaps | Store | Yes | N/A |
| pop3 | Store | No | Yes |
| pop3s | Store | Yes | N/A |
| smtp | Transport | No | Yes |
| smtps | Transport | Yes | N/A |

Prerequisites to Send EMail:

To send an e-mail using your Java Application is simple enough but to start with you should have JavaMail API(mail-1.4.7.jar) and Java Activation Framework (JAF - `activation-1.1.1.jar`) installed on your machine.

> Note: If you are using JDK 1.6.0_10 or later then no need to worry about JAF, Which is included and available on `javax.activation` package. We suggest you use version 1.1.1 of JAF as if you use JDK version lesthan JDK 1.6.0_10.

---

<img src="https://blog.mailfence.com/wp-content/uploads/2018/02/cropped-mf_social_cover-1.jpg" width="700" height="200">

#### [Digital signatures](https://blog.mailfence.com/how-do-digital-signatures-work/) and [end-to-end email encryption](https://blog.mailfence.com/end-to-end-email-encryption/)

> [Electronic Signature](https://en.wikipedia.org/wiki/Electronic_signature)

<img title="digital signature/ Signature verification " src="https://blog.mailfence.com/wp-content/uploads/2017/03/800px-Digital_Signature_diagram.png" alt="digital signature" width="800" height="600">

A digital signature only requires the sender (the signer) to have cryptographic keys (a private key and a public key). The sender signs the message locally on his/her device (using sender’s private key). Furthermore, the receiver verifies it on his device by using sender’s public key. The process works as follows:

 1. Alice (sender) generates a key pair and shares her public key with Bob (a one-time pre-requisite).
 2. Alice signs the message using her private key in her device and sends the message to Bob.
 3. Bob receives the signed message on his device and verifies the signature using Alice’s public key.

> [Pretty Good Privacy](https://en.wikipedia.org/wiki/Pretty_Good_Privacy) end-to-end email encryption

<img alt="" src="https://upload.wikimedia.org/wikipedia/commons/thumb/4/4d/PGP_diagram.svg/500px-PGP_diagram.svg.png" decoding="async" width="600" height="521">

End-to-end email encryption requires both sender and recipient to have a pair of cryptographic keys. There is one private key and one public key. The sender encrypts the message locally on his device using the recipient’s public key. The receiver decrypts it on his device using his private key. The process works as follows:

 1. Alice (sender) and Bob (recipient) both generate their key pairs and share their public keys with each other. They keep their private key ‘private’ as the name suggests. You only need to generate your keys once when creating an encrypted email account.
 2. Alice encrypts the message using Bob’s public key in her device and sends it to Bob.
 3. Bob receives the encrypted message on his device and decrypts it using his private key.

With real end-to-end encryption, also called “client-side encryption” or “zero access”,  all encryption and decryption happen on the users’ devices. End-to-end encryption thus prevents any intermediary from reading user data and guarantees the confidentiality of the data much more than SSL/TLS or STARTTLS.

----

> StackPosts:

 * [Java - Email Signing](https://stackoverflow.com/q/24738657/5081877)
 * [Adding Security Provider multiple times in Java application](https://stackoverflow.com/a/45198599/5081877)

> [Third-Party Products](https://javaee.github.io/javamail/ThirdPartyProducts)