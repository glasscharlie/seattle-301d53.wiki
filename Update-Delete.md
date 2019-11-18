-Many older pages use the following notation to indicate that the data should be sent to the same page that contains the form; this was required because until HTML5, the action attribute was required. This is no longer needed

-The method attribute - This attribute defines how data is sent. The HTTP protocol provides several ways to perform a request; HTML form data can be transmitted via a number of different ones, the most common of which are the GET method and the POST method.

security concerns:
-Cross-Site Scripting (XSS) and Cross-Site Request Forgery (CSRF) are common types of attacks that can occur when you display data sent by a user back to the user or to another user.

-SQL injection is a type of attack that tries to perform actions on a database used by the target web site.

-HTTP header injection and email injection - These kinds of attacks can occur when your application builds HTTP headers or emails based on the data input by a user on a form

-Be paranoid: Never trust your users - All data that comes to your server must be checked and sanitized. Always. No exception.