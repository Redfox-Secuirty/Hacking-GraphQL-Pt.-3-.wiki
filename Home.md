In [Part 2](https://redfoxsec.com/blog/hacking-graphql-part-2/) of the Hacking GraphQL series, we discussed the GraphQL DoS attack. In Part 3, we’re going to try to exploit the SQLi vulnerability, included in the [OWASP Top Ten Web Application Security Risks](https://owasp.org/www-project-top-ten/). In this blog post, we will use the same setup as [Part](https://redfoxsec.com/blog/hacking-graphql-part-1/)[ 1](https://redfoxsec.com/hacking-graphql-part-1) of the series i.e., [GraphQL Security Labs](https://github.com/david3107/graphql-security-labs).

A [SQL injection](https://owasp.org/www-community/attacks/SQL_Injection) attack consists of insertion or “injection” of a SQL query via the input data from the client to the application. A successful SQL injection exploit can read sensitive data from the database, modify database data (Insert/Update/Delete), execute administration operations on the database (such as shutdown the DBMS), recover the content of a given file present on the DBMS file system and in some cases issue commands to the operating system. SQL injection attacks are a type of injection attack, in which SQL commands are injected into data-plane input in order to affect the execution of predefined SQL commands.

GraphQL, on its own, doesn’t provide protection against injection attacks. For instance, if the development team fails to use parameterized queries, and if parameters in queries and mutations interact directly with back-end code, then there is a high chance that the application may fall prey to a SQL injection attack. For this reason, the same web application security risks apply to GraphQL. 

# **GraphQL & SQL Injection**

To begin with, we’ll use [dirsearch](https://github.com/maurosoria/dirsearch) to search for potential directories and files in the web server. The tool reveals one interesting page i.e., the “admin” page.

![image](https://github.com/Redfox-Secuirty/Hacking-GraphQL-Pt.-3-/assets/173128884/b0db892e-796a-4cd7-9204-7a75d7b613c5)

`Dirsearch Tool`

![image](https://github.com/Redfox-Secuirty/Hacking-GraphQL-Pt.-3-/assets/173128884/78e8d29c-b59c-43fb-b5b0-886d91b01bf6)
![image](https://github.com/Redfox-Secuirty/Hacking-GraphQL-Pt.-3-/assets/173128884/92900c20-606f-41de-add8-bb1a35f0605e)

`“Admin” Page`

Locate the GraphQL query that executes this transaction.  Now we’ll try to fetch some information for valid as well as invalid users. For this we can use the following payload:

`' UNION SELECT uuid, username, null, null FROM users --")`

![image](https://github.com/Redfox-Secuirty/Hacking-GraphQL-Pt.-3-/assets/173128884/ff46ebb5-0360-4674-b452-107f893e436e)

**Note:** To get to the GraphQL client navigate to the /graphql page.

By now we are certain that the username parameter is vulnerable to SQL injection and it appears to be a UNION based SQL Injection. Now, we’ll try to retrieve the admins:

![image](https://github.com/Redfox-Secuirty/Hacking-GraphQL-Pt.-3-/assets/173128884/c8abb60a-6837-4364-bf57-530e43f3670c)

Next, we can try to get the password of user ‘user1’:

![image](https://github.com/Redfox-Secuirty/Hacking-GraphQL-Pt.-3-/assets/173128884/4425c0d9-135a-4b10-b19b-3a32edb92e3d)

As can be seen above, we’re unable to retrieve the password of user ‘user1’. The following could be potential reasons:

> * The query only returns one row (the first row)

> * We cannot see the password value as the GraphQL User Object model excludes the password column/field

![image](https://github.com/Redfox-Secuirty/Hacking-GraphQL-Pt.-3-/assets/173128884/9a88cbad-90a6-4df4-91b3-414e52b97cc4)

`Source code (app.py)`

This means that if we want to retrieve the password, we’ll need to exfiltrate it from the database in another variable that is not explicitly excluded.

The easiest approach, to retrieve the password, is to return ‘password’ for all columns.

![image](https://github.com/Redfox-Secuirty/Hacking-GraphQL-Pt.-3-/assets/173128884/9a5bc371-97bd-4c88-9631-4a85f922c03f)

As we can be see above, we get the password in the Username field.

### **Mitigation**

The source of the problem is when the user input is passed from GraphQL to another interpreter such as SQL/NoSQL/ORM, OS, LDAP, XML etc.

> * Validate the input when receiving the data via a GraphQL query.

> * Use parameterized queries at the backend to handle the data.

> * Sanitize the GraphQL response before the client renders it.

> * Use and implement proper content security policy for all web pages.

[Redfox Security](https://redfoxsec.com/) is a diverse network of expert security consultants with a global mindset and a collaborative culture. If you are looking to improve your organization’s security posture, [contact us](https://redfoxsec.com/contact-us/) today to discuss your security testing needs. Our team of security professionals can help you [identify vulnerabilities and weaknesses in your systems and provide recommendations to remediate them](https://redfoxsec.com/services/). To schedule a call with one of our technical specialists, call 1-800-917-0850 now.

“Join us on our journey of growth and development by signing up for our comprehensive [courses](https://training.redfoxsec.com/).“