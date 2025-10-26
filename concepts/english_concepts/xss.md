# XSS (Cross-Site Scripting)

**Description:**  
XSS is a web vulnerability that allows an attacker to inject and execute JavaScript in other users’ browsers via unsanitized input. The injected script runs in the context of the vulnerable page.

**Main types:**  
- **Reflected XSS:** the payload is reflected in the immediate response (e.g., URL parameters).  
- **Stored XSS:** the payload is stored on the server (e.g., in a database) and later served to other users.  
- **DOM-based XSS:** the vulnerability exists in client-side code when the DOM is manipulated with untrusted data.

**Basic detection concepts:**  
- Inspect inputs that are rendered in the page (forms, parameters, comments).  
- Insert controlled payloads and observe whether they are rendered or executed.  
- Trace the input-to-output flow to see if data is sanitized.

**Possible impact:**  
- Theft of cookies or session tokens.  
- Execution of actions on behalf of the user.  
- Content manipulation or redirection.

**Mitigations:**  
- Escape or encode data according to the output context (HTML, attributes, JavaScript).  
- Implement Content Security Policy (CSP) to restrict script sources.  
- Avoid inserting unsanitized HTML; use sanitization libraries when necessary.

**Ethics:**  
Perform XSS testing only in authorized environments and report vulnerabilities responsibly.