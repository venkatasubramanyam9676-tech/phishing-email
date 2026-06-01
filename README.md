Task 2: Analyze a Phishing Email Sample
Objective

Identify phishing characteristics in a suspicious email sample and understand common phishing techniques used by attackers.

Tools Used

* Email Client / Saved Email Sample
* Online Email Header Analyzer
* Web Browser

Sample Phishing Email

From: support@paypa1-security.com 
To: user@example.com 
Subject: Urgent! Your Account Will Be Suspended

Dear Customer,

We detected unusual activity on your account. Your account will be suspended within 24 hours unless you verify your information immediately.

Please click the link below to verify your account:

"http://paypal-security-verification.xyz/login"

Failure to act may result in permanent account suspension.

Thank you, 
PayPal Security Team

Phishing Indicators Found
1. Suspicious Sender Address

* The sender uses paypa1-security.com instead of the legitimate PayPal domain.
* The letter "l" is replaced with the number "1" to deceive users.


2. Urgent and Threatening Language

* Uses urgency to pressure the recipient.
* Examples:
o “Urgent!"
o "Account Will Be Suspended"
o "Within 24 Hours"
3. Suspicious Link

* The URL does not belong to the official PayPal website.
* Domain used: paypal-security-verification.xyz
* Official PayPal domain: paypal.com

4. Generic Greeting

* Uses "Dear Customer" instead of the recipient's actual name.
5. Social Engineering Techniques

* Attempts to create fear and panic.
* Encourages immediate action without verification.

6. Credential Theft Attempt

* The link may redirect users to a fake login page designed to steal usernames and passwords.


Header Analysis

Findings
* Sender domain does not match the claimed organization.
* SPF/DKIM authentication may fail.
* Reply-To address may differ from the sender's address.
* Email origin may come from an untrusted mail server.


Tools for Header Analysis

* MXToolbox Header Analyzer
* Mailheader Analyzer
* Google Message Header Analyzer

Conclusion

The analyzed email exhibits multiple phishing characteristics, including email spoofing, suspicious links, urgency tactics, generic greetings, and social engineering techniques. Users should avoid clicking unknown links, verify sender authenticity, and report suspicious emails to prevent credential theft and other cyber threats.

Outcome

* Learned to identify phishing emails.
* Understood email spoofing techniques.
* Performed basic email header analysis.
* Recognized social engineering tactics used by attackers.
* Improved awareness of email-based cyber threats.

