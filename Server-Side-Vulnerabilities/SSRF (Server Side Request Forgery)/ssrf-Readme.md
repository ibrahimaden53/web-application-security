# What i learned
- I learned that when an attacker targets an application and if i send requests to an unintended location its called SSRF.
- Attacker now makes the application send requests back to the server using its own loopback 127.0.0.1 address
- Also if the request is made from a local machine it is then given direct access to protected info and bypassing all checks

# Labs i solved
1- Basic SSRF against another back-end system
- This lab showed how we can perform ssrf when backend is on localhost:8080
- I Intercepted the request of stock status in burp intruder and changed the url parameter to 192.168.0.1:8080/admin and set the payload to '1' from 1 - 255 as last octet wasnt disclosed. 
- And i got 229 as the last octet and i replaced 1 with 229 and then send the request in the response i found /delete/user/carlos and i appended it and deleted the user

# Prevention
- Only let your server connect to specific, trusted websites you pre-approve—never let a user enter just any web address
- The server should not show complete results on screen to any user
- Provide the server an allowlist where it should talk with rather than a bypass or blocklist.

## References and Material
[SSRF - portswigger](https://portswigger.net/web-security/learning-paths/server-side-vulnerabilities-apprentice/ssrf-apprentice/ssrf/ssrf-attacks-against-the-server)
