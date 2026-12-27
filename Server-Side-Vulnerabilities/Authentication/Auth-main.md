# Authentication

## What is Authentication?

Authentication is basically the process of verifying whether a user is actually who they claim to be. Most websites do this using a username and password. Some also have an additional security layer like 2FA (Two-Factor Authentication).

While learning about authentication, I explored a few ways in which attackers can take advantage of weaknesses in login systems, how you can bypass it and how it should be more secured.

## What I Learned

### 1. Password-Based Attacks (Sniper Attack)

I learned how password-based attacks can be performed using Burp Suite Intruder.

And how it detects correct username and correct password by doing continuous login attempts.

The Sniper attack uses one payload position at a time, making it useful for testing individual values in a request.

### 2. Username Enumeration

Username enumeration happens when a website reveals whether a username exists or not.

I learned that this can happen through different error messages, response lengths or even differences in response times.

This information can help an attacker identify valid usernames.

### 3. Brute-Force Attacks

A brute-force attack involves trying different password combinations until the correct one is found.

While practising, I explored how weak login protection can make accounts vulnerable to these attacks.

I also learned why rate limiting and proper login protection are important.

### 4. 2FA Bypass

2FA adds another layer of security after entering the username and password.

I explored how weaknesses in the authentication process can sometimes allow an attacker to bypass this additional verification step.

This helped me understand why 2FA needs to be properly implemented and enforced throughout the login process.

## My Practical Experience

**Platform:** PortSwigger Web Security Academy

**Tool:** Burp Suite Community Edition

Topics practised:
- Password-based attacks using Sniper.
- Username enumeration.
- Brute-force attacks.
- Bypassing 2FA.

I used Burp Suite to inspect and modify HTTP requests, observe server responses and understand how the login process works.

## How Can These Issues Be Prevented?

Some ways to improve authentication security:

1. Use generic error messages instead of revealing whether a username exists.
2. Implement rate limiting to prevent repeated login attempts.
3. Encourage strong and unique passwords.
4. Monitor suspicious login activity.
5. Make sure 2FA is properly enforced before granting access to protected pages.

## Key Takeaway

This topic helped me understand that having a username and password is not enough to make a login system secure.

Even small weaknesses in the authentication process can put user accounts at risk. I also got more comfortable using Burp Suite to investigate login requests and responses.

## Resources

- [PortSwigger – Authentication](https://portswigger.net/web-security/authentication)

---

*Learning and practising through authorised PortSwigger labs.*
