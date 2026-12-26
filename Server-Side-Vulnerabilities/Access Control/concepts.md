# Access Control
## 1. What is Access Control?
Access control is a vulnerability type where users unintended to get access to a system gets access by means of hacking or bypassing the security.

## 2. How does it happen?
It can occur mainly when the attackers perform Horizontal / vertical privilege escalation.
Entities like passwords / GUID's / User ids if present in masked inputs in URL's or if easily accesible inside the web pages.

## 3. Common indicators
- Unprotected functionalities
- Loosened protection towards pwds, etc
- Easily accessed robots.txt files
- Changing values from parameters and getting accesses.

## 4. Potential Impact
Depending on the application's permissions,an attacker may access sensitive files, configuration files or other unintended server resources.

## 5. What I learned
I learned why maintaining a protected system is important to avoid any user getting unintended permissions/ access to a same or higher level accounts.

## Reference
PortSwigger Web Security Academy: https://portswigger.net/web-security/access-control
Ref # 2 - https://portswigger.net/web-security/learning-paths/server-side-vulnerabilities-apprentice/path-traversal-apprentice/file-path-traversal/lab-simple
