# owasp--juicebox
Objective: Find and report common web security issues in a vulnerable app (OWASP Juice Shop). Tools : OWASP Juice Shop, Burp Suite, Kali Linux (optional), Browser Dev Tools
<style> </style>
# owasp-juicebox Objective: Find and report common web security issues in a vulnerable app (OWASP Juice Shop). Tools : OWASP Juice Shop, Burp Suite, Kali Linux (optional), Browser Dev Tools Web Vulnerability Testing using OWASP Juice Shop
Objective Identify and report common web application vulnerabilities by testing the intentionally vulnerable OWASP Juice Shop application.
Tools & Environment OWASP Juice Shop (vulnerable web app) Kali Linux VM Burp Suite (for intercepting and modifying requests) Browser Developer Tools (DOM inspection, console)
Setup & Access Install and run
OWASP Juice Shop locally: docker run --rm -p 3000:3000 bkimminich/juice-shop Access it at: http://localhost:3000
Ensure Burp Suite is configured with browser proxy for request interception.
Vulnerabilities Tested
1.     Cross-Site Scripting (XSS) Payload Injected:
2.      <script> alert("XSS") </script>Screenshot evidence:


