# What i learned
- No checks at all: The server just accepts anything and lets you run it straight from the uploads folder.
- Weak header checks: The server only looks at the Content-Type header, which is super easy to fake in Burp Suite.
- Hiding code inside real images: Even when the server checks the actual file contents (magic bytes), attackers can hide malicious PHP code inside the metadata/comments of a valid image (a polyglot file)

# Labs i solved
1- Web shell upload via Content-Type restriction bypass
- I learned how you can modify the content-type in the file header in the post request and upload a web shell.
- I tried uploading the exploit1.php file through the front end and it denied.
- Then i took that post request and in repeater i changed its content type from 'application-octet' ->> 'image/jpeg' and click on send.
- Then i took the get request of the file from proxy and in repeater i changed the first line to 
GET /files/avatars/exploit1.php HTTP/2 and clicked on send
- Instantly i got the secret key xiy8LbvzFxxyWliLXr9xygEnam6zsdHj

# Prevention
- Restrict only few MIME types to be uploaded i.e allowlists for file types
- Maintain strict rules in the system that the content type in the POST requests cant be modified, where attacker can easily manipulate and bring in scripts saying its an image.
- Never trust the Content-Type header or filename alone, as both can be forged. Inspect the actual binary file signature (magic bytes) on the server to confirm the content matches its extension

## References and Material
[File upload exploitation Vuln - portswigger](https://portswigger.net/web-security/learning-paths/server-side-vulnerabilities-apprentice/file-upload-apprentice/file-upload/lab-file-upload-web-shell-upload-via-content-type-restriction-bypass)
