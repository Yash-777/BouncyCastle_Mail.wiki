#### Exceptions

> [NoClassDefFoundError : stackoverflow](https://stackoverflow.com/a/62003539/5081877)
```
javax.servlet.ServletException: org.glassfish.jersey.server.ContainerException: 
   java.lang.NoClassDefFoundError: org/bouncycastle/jce/provider/BouncyCastleProvider
	org.glassfish.jersey.servlet.WebComponent.serviceImpl(WebComponent.java:432)
```

Bouncy Castle Provider » [1.46](https://mvnrepository.com/artifact/org.bouncycastle/bcprov-jdk16/1.46)
```xml
<dependency>
    <groupId>org.bouncycastle</groupId>
    <artifactId>bcprov-jdk16</artifactId>
    <version>1.46</version>
</dependency>
```


#### Links
 

 * [stackoverflow: Reading encrypted email](https://stackoverflow.com/questions/11079848/reading-encrypted-email)
 * [`stackoverflow:` How to verify signature & decrypt a ; Encrypted & Signed content](https://stackoverflow.com/a/45038810/5081877)
 * [stackoverflow: Malformed content exception while trying to get the signature from a certificate](https://stackoverflow.com/q/35866590/5081877)
 * [`stackoverflow:` Using Java Mail to verify an email with signature from Outlook 2013](https://stackoverflow.com/a/57722857/5081877)
 * [stackoverflow: How to read text inside body of mail using javax.mail](https://stackoverflow.com/q/11240368/5081877)
 
```
https://www.technologybytes.net/archive/1
https://www.researchgate.net/figure/Simplified-scheme-of-a-blockchain-transaction_fig2_334361184
https://blog.mailfence.com/how-do-digital-signatures-work/
https://flylib.com/books/en/1.274.1/cms_and_s_mime.html
```

> https://www.hostinger.com/tutorials/email/pop3-imap-smtp-protocols-explained-ports
![](https://www.hostinger.com/tutorials/wp-content/uploads/sites/2/2017/01/how-email-works.jpg)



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

> Certificate [Wrong Pass]


```
C:\keys>keytool -list -v -keystore myx509.ks -storepass badPw
keytool error (likely untranslated): java.io.IOException: Keystore was tampered with, or password was incorrect

java.io.IOException: PKCS12 key store mac invalid - wrong password or corrupted file.
at org.bouncycastle.jcajce.provider.keystore.pkcs12.PKCS12KeyStoreSpi.engineLoad(Unknown Source)
at java.security.KeyStore.load(KeyStore.java:1445)
```