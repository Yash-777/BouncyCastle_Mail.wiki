
> CipherKeyEncryptString

```
binaryString:32
encrypted:=(ﾪ￹
>>ﾘ￤￑EeD￪￼ￏ{ￜﾨ|ﾋrI￨￀ﾀTOﾟ
decrypted:Hello World, My Name Yash
encrypted: ﾸ_ﾻ￀ﾚ￸:ﾒ~￸EA￩￼vsￇR5[H￲￨;a<ﾂﾃ;￀
Decrypted: Hello World, My Name Yash
```

```java
import java.nio.charset.StandardCharsets;
import java.security.AlgorithmParameters;
import java.security.InvalidKeyException;
import java.security.Key;
import java.security.NoSuchAlgorithmException;

import javax.crypto.BadPaddingException;
import javax.crypto.Cipher;
import javax.crypto.IllegalBlockSizeException;
import javax.crypto.NoSuchPaddingException;
import javax.crypto.spec.IvParameterSpec;
import javax.crypto.spec.SecretKeySpec;
/*** Encryption and Decryption of String data; PBE(Password Based Encryption and Decryption)
* @author Yash
* https://stackoverflow.com/a/32583766/5081877
* https://stackoverflow.com/questions/992019/java-256-bit-aes-password-based-encryption
*/
public class CipherKeyEncryptString {
    static String algorithm = "AES", transformation = "AES";
    public static void main(String[] args) throws Exception {
        String text = "Hello World, My Name Yash";
        // Key length not 128/192/256 bits.
        String key = 
                //"Bar12345Bar12345"; // 128 bit key
                "e8ffc7e56311679f12b6fc91aa77a5e4"; // 256-bit AES keys
        
        byte[] bit = key.getBytes(StandardCharsets.UTF_8);
        System.out.println("Bytes:"+bit.length);
        
        // Check encoded sizes
        String encryptedString = getEncryptedString(text, key);
        getDecryptedString(encryptedString, key);
        
        
        /* Encrypt the message. */
        Key aesKey = new SecretKeySpec(key.getBytes(), algorithm);
        Cipher cipherIV = Cipher.getInstance("AES/CBC/PKCS5Padding");
        
        cipherIV.init(Cipher.ENCRYPT_MODE, aesKey);
        AlgorithmParameters params = cipherIV.getParameters();
        byte[] iv = params.getParameterSpec(IvParameterSpec.class).getIV();
        byte[] ciphertext = cipherIV.doFinal(text.getBytes(StandardCharsets.UTF_8));
        StringBuilder sb = new StringBuilder();
        for (byte b: ciphertext) {
            sb.append((char)b);
        }
        // the encrypted String
        String enc = sb.toString();
        System.out.println("encrypted: " + enc);
        
        /* Decrypt the message, given derived key and initialization vector. */
        cipherIV.init(Cipher.DECRYPT_MODE, aesKey, new IvParameterSpec(iv));
        byte[] doFinal = cipherIV.doFinal(ciphertext);
        String plaintext = new String(doFinal, StandardCharsets.UTF_8);
        System.out.println("Decrypted: "+plaintext);
    }
    public static String getEncryptedString(String text, String key) 
            throws NoSuchAlgorithmException, NoSuchPaddingException, IllegalBlockSizeException, BadPaddingException, InvalidKeyException {
        // Create key and cipher
        Key aesKey = new SecretKeySpec(key.getBytes(), algorithm);
        Cipher cipher = Cipher.getInstance(transformation);
        
        // encrypt the text
        cipher.init(Cipher.ENCRYPT_MODE, aesKey);
        byte[] encrypted = cipher.doFinal(text.getBytes());
        
        StringBuilder sb = new StringBuilder();
        for (byte b: encrypted) {
            sb.append((char)b);
        }
        
        // the encrypted String
        String enc = sb.toString();
        System.out.println("encrypted:" + enc);
        return enc;
    }
    public static String getDecryptedString(String enc, String key)
            throws NoSuchAlgorithmException, NoSuchPaddingException, InvalidKeyException, IllegalBlockSizeException, BadPaddingException {
        
        // Create key and cipher
        Key aesKey = new SecretKeySpec(key.getBytes(), algorithm);
        Cipher cipher = Cipher.getInstance(transformation);
        
        // now convert the string to byte array for decryption
        byte[] bb = new byte[enc.length()];
        for (int i=0; i<enc.length(); i++) {
            bb[i] = (byte) enc.charAt(i);
        }
        
        // decrypt the text
        cipher.init(Cipher.DECRYPT_MODE, aesKey);
        byte[] doFinal = cipher.doFinal(bb);
        
        String decrypted = new String(doFinal);
        System.err.println("decrypted:" + decrypted);
        return decrypted;
    }
}
```