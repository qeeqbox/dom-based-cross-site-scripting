<p align="center"> <img src="https://raw.githubusercontent.com/qeeqbox/dom-based-cross-site-scripting/main/content/dom-based-cross-site-scripting.svg"></p>

## DOM-Based Cross-Site Scripting (DOM XSS)
DOM-Based Cross-Site Scripting (DOM XSS) is a type of XSS security vulnerability where client-side JavaScript processes data controlled by an attacker and writes it to the Document Object Model (DOM) using unsafe methods. The malicious script executes entirely within the victim's browser and is never processed or reflected by the server.

## How DOM XSS Works
1. Identify Attacker-Controlled Input: The attacker identifies data sources controlled by the client, such as URL parameters, URL fragments (location.hash), cookies, localStorage, sessionStorage, or other browser-controlled values.
2. Inject Malicious Input: The attacker supplies harmful JavaScript through one of these client-side inputs.
3. Unsafe DOM Manipulation: The application’s JavaScript inserts the attacker-controlled data into the DOM using unsafe methods like `innerHTML`, `outerHTML`, `document.write()`, or `insertAdjacentHTML()` without proper output encoding or sanitization.
4. Script Execution: The browser interprets the injected content as executable HTML or JavaScript and runs the attacker's code.

## Impact of DOM XSS
- Session Hijacking: Attackers may steal session identifiers or authentication tokens stored in the browser, allowing them to impersonate the victim.
- Sensitive Data Theft: Attackers can access sensitive information available in the browser, including personal data, application data, or information displayed on the page.
- Unauthorized Actions: Attackers can execute JavaScript in the victim's browser to perform actions with the victim's permissions, such as altering settings or submitting requests.
- Website Manipulation: Attackers can alter page content, inject fake forms, display misleading information, or redirect users to malicious websites.

## Mitigation of DOM XSS
- Use Safe DOM APIs: Utilize methods like `textContent`, `innerText`, or `createTextNode()` instead of unsafe methods such as `innerHTML`, `outerHTML`, `document.write()`, or `insertAdjacentHTML()` when displaying untrusted data.
- Treat Client-Side Input as Untrusted: Treat data from URL parameters, URL fragments (location.hash), cookies, localStorage, sessionStorage, and other browser-controlled sources as untrusted. Apply appropriate encoding or sanitization before inserting any data into the DOM.
- Avoid Dangerous JavaScript Functions: Steer clear of using `eval()`, `Function()`, `setTimeout()` with string arguments, `setInterval()` with string arguments, and other APIs that execute dynamically generated code.
- Implement Content Security Policy (CSP): Use CSP headers to restrict which sources can execute scripts and reduce the impact of any injected JavaScript.
- Use Modern Frameworks Safely: Utilize frameworks that automatically escape user input by default. Avoid bypassing built-in protections unless the content has been properly sanitized.

## DOM XSS Example
Clone this current repo recursively
```sh
git clone --recurse-submodules https://github.com/qeeqbox/dom-based-cross-site-scripting
```
Run the webapp using Python
```sh
python3 dom-based-cross-site-scripting/vulnerable-web-app/webapp.py
```
Open the webapp in your browser 127.0.0.1:5142
<p align="center"> <img src="https://raw.githubusercontent.com/qeeqbox/dom-based-cross-site-scripting/main/content/1.png"></p>
Right-click on the page and click on View Page source, the page source will show the static content, one of the contents is JavaScript that handles the fragment identifier (# symbol) in the URL, which is meant to move users into specific sections of the page
<p align="center"> <img src="https://raw.githubusercontent.com/qeeqbox/dom-based-cross-site-scripting/main/content/2.png"></p>
If you type the URL + #test, it will take you to the test section, it does not exist but the test keyword gets embedded in the page
<p align="center"> <img src="https://raw.githubusercontent.com/qeeqbox/dom-based-cross-site-scripting/main/content/3.png"></p>
A threat actor could embed a malicious payload and send it to a victim using social engineering attacks. If the victim falls for it, their browser will execute a malicious payload
<p align="center"> <img src="https://raw.githubusercontent.com/qeeqbox/dom-based-cross-site-scripting/main/content/4.png"></p>

## Code
This logic will check the current URL for fragment identifiers. If # is part of the URL, it will pass it to the flash_message() function
```js
jQuery(document).ready(function($) {
  if (window.location.hash) {
    let hash_value = window.location.hash.substring(1);
      flash_message(`Moving to ${decodeURIComponent(hash_value)} section`)
  }
});
```
The flash_message() function embeds the user-controlled input directly into a div box without sanitizing it
```py
function flash_message(msg) {
  $("#error-dialog-box").html(msg)
  $("#error-dialog-box").dialog("open");
}
```

