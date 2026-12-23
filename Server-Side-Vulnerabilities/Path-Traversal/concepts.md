# Path Traversal
## 1. What is Path Traversal?
Path Traversal, also known as Directory Traversal, is a web security vulnerability that allows an attacker to access files outside the intended directory on a server.

## 2. How does it happen?
It occurs when an application accepts user-controlled file paths without proper validation or sanitisation.
An attacker may manipulate file paths using directory traversal sequences to access unintended files.

## 3. Common indicators
- User-controlled filename parameters.
- File download functionality.
- Image retrieval endpoints.
- Improper file path validation.

## 4. Potential Impact
Depending on the application's permissions,an attacker may access sensitive files, configuration files or other unintended server resources.

## 5. What I learned
I learned how applications handle file paths and why validating user input is important for web application security.

## Reference
PortSwigger Web Security Academy: https://portswigger.net/web-security/file-path-traversal
Ref # 2 - https://portswigger.net/web-security/learning-paths/server-side-vulnerabilities-apprentice/path-traversal-apprentice/file-path-traversal/lab-simple
