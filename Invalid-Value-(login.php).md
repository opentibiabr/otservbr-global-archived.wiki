It's a 99% chance to you found your problem following these steps:

1. Go to [https://login-tester.tibia.io](https://login-tester.tibia.io)
2. Set up your endpoint (ends with login.php) and mark flag "Use random credentials"
3. Click on send and check the right panel.

If you get a `??? - unknown error` or `4xx` probably you entered a **wrong endpoint** or **he is not online** (check web server and firewall) or CORS are blocking us to make a request to your server. If this not solves, check browser console to read more info about that.

If you get a `SyntaxError: JSON Parse error` or `500`, he doesn't return an expected message like JSON. Check the error log or the body of content if have some PHP warning message or error and fix it and try again.
