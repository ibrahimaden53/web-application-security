# Access Control - Lab Writeup
## Platform
PortSwigger Web Security Academy

## Lab
Data stored Forgeable Cookie, simple case

## Difficulty
Apprentice

## Objective
Understand how admin status can be changed in cookie which results to getting access to other accounts.

## Tools I Used
- Portswigger lab
- Burp suite
- Burp Repeator
- Burp Browser
- Burp Proxy

## Methodology
1. Opened Burpsuite Browser
2. Turned intercept on and entered Lab url from burp browser, i entered login details in burp browser and clicked login
3. In burp suite under requests i saw cookie parameter with value=false changed to true and again in request get cookie admin = true
4. stopped intercept, and in browser admin panel button appeared
5. Again i clicked intercept and clicked on admin panel and in suite i changed 2 times to true
6. Stopped intercepting again and in browser it got carlos - i deleted the user .. and done.


## My Key Learnings
- How data stored in cookies and be altered and giving access unknowingly
- How short time the access remains in the cookie

## Lab status
Completed
