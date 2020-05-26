#### BouncyCastle <sup>[baeldung.com](https://www.baeldung.com/java-bouncy-castle)</sup>

BouncyCastle is a Java library that complements the default Java Cryptographic Extension (JCE).

Example using Java Mail API - [MailServiceImpl](https://github.com/Yash-777/AngularSpringProject/blob/master/src/main/java/com/github/service/MailServiceImpl.java)
```java
MailcapCommandMap mc = (MailcapCommandMap) CommandMap.getDefaultCommandMap();
mc.addMailcap("text/html;; x-java-content-handler=com.sun.mail.handlers.text_html");
mc.addMailcap("text/xml;; x-java-content-handler=com.sun.mail.handlers.text_xml");
mc.addMailcap("text/plain;; x-java-content-handler=com.sun.mail.handlers.text_plain");
mc.addMailcap("multipart/*;; x-java-content-handler=com.sun.mail.handlers.multipart_mixed");
mc.addMailcap("message/rfc822;; x-java-content-handler=com.sun.mail.handlers.message_rfc822");
CommandMap.setDefaultCommandMap(mc);
```

Java Mail signing<sup>[stack](https://stackoverflow.com/a/42701516/5081877)</sup>
```
mc.addMailcap("application/pkcs7-signature;; x-java-content-handler=org.bouncycastle.mail.smime.handlers.pkcs7_signature");
mc.addMailcap("application/pkcs7-mime;; x-java-content-handler=org.bouncycastle.mail.smime.handlers.pkcs7_mime");
mc.addMailcap("application/x-pkcs7-signature;; x-java-content-handler=org.bouncycastle.mail.smime.handlers.x_pkcs7_signature");
mc.addMailcap("application/x-pkcs7-mime;; x-java-content-handler=org.bouncycastle.mail.smime.handlers.x_pkcs7_mime");
mc.addMailcap("multipart/signed;; x-java-content-handler=org.bouncycastle.mail.smime.handlers.multipart_signed");
```

----

> [java.security.KeyStoreException: PKCS12 not found](https://stackoverflow.com/a/61952755/5081877)

 * [Bouncycastle cannot load when I redeploy application](https://stackoverflow.com/a/10466909/5081877)

```java
keystore = KeyStore.getInstance("PKCS12", "BC");
```