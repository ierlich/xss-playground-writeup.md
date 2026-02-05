# XSS Playground – Cross-Site Scripting Writeup

## Platform
Hacker101 (XSS Playground)

## Objective
Practice identifying and exploiting Cross-Site Scripting (XSS) vulnerabilities by analyzing how user input is handled and embedded in client-side code.

## Recon
Reviewed application behavior to understand where and how user-controlled input is reflected in the page.  
Observed that input was embedded directly into a JavaScript context without proper sanitization.

## Vulnerability
Identified a reflected XSS vulnerability caused by improper handling of user input inside a JavaScript string.  
The application failed to properly escape special characters before embedding input into client-side code.

## Exploitation
Used manual input manipulation to break out of the existing JavaScript context and inject executable code.  
Confirmed successful execution by triggering client-side script execution in the browser.

## Impact
Successful exploitation could allow an attacker to:
- Execute arbitrary JavaScript in the victim’s browser
- Steal session information
- Perform actions on behalf of the victim
- Deliver malicious client-side payloads

## Lessons Learned
- Context-aware output encoding is critical for preventing XSS
- Input sanitization must match the execution context (HTML, JavaScript, attributes)
- Manual testing is essential for identifying client-side vulnerabilities
