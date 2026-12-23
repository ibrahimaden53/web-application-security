# Path Traversal - Lab Writeup
## Platform
PortSwigger Web Security Academy

## Lab
File path traversal, simple case

## Difficulty
Apprentice

## Objective
Understand and demonstrate a path traversal vulnerability in an authorised lab environment.

## Tools I Used
- Portswigger lab
- Burp suite
- Burp Repeator
- Burp Browser
- Burp Proxy

## Methodology
1. Opened Burpsuite Browser
2. Turned intercept on and entered Lab url from burp browser
3. Explored different HTTP requests under Proxy tab
4. Right clicked on one request showing filename = 21.jpg and clicked send to repeator
5. Shifted to repeator tab and under Request>Petty> Get
6. changed Filename to ../../../etc/passwd and pressed send
7. It then returned the response which by passed the whole directory and got me the passwd file

## My Key Learnings
- How directories are by passed without knowing actual file path of the required file
- How ../../../ works
- How burp suite HTTP and repeators work

## Lab status
Completed
