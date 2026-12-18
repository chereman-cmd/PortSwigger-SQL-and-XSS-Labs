# PortSwigger-SQL-and-XSS-Labs
Write-ups for PortSwigger SQL Injection and XSS labs.

# PortSwigger Web Security Academy – SQL Injection and Cross-Site Scripting (XSS) Labs

## 1. Introduction

In this practical work, I practiced three labs from PortSwigger Web Security Academy related to SQL Injection and Cross-Site Scripting (XSS).
SQL Injection is a vulnerability that allows attackers to interfere with database queries. Cross-Site Scripting (XSS) happens when an attacker can inject JavaScript code into a web application, which may execute in another user's browser.
While working on these labs, I learned how to identify these vulnerabilities and test them using Burp Suite.

## 2. Objectives

- To understand how SQL Injection and XSS vulnerabilities work.
- To practice identifying security weaknesses in web applications.
- To use Burp Suite to inspect and modify HTTP requests.
- To learn how attackers can retrieve database information through SQL Injection.
- To understand how JavaScript injection can happen through stored and reflected user input.

## 3. Tools

- PortSwigger Web Security Academy
- Burp Suite
- Web Browser 
  

## 4. Practical Lab Exercises

### Lab 1: SQL Injection Attack – Listing the Database Contents on Non-Oracle Databases

Objective: To identify the database table containing usernames and passwords and retrieve the login credentials of the administrator account.

Methodology:

1. First, I opened the lab and selected a product category from the website.
2. Then, I opened Burp Suite and captured the HTTP request containing the category parameter.
3. I sent the request to Burp Suite Repeater to test the SQL Injection vulnerability.
4. I used `ORDER BY` statements to determine the number of columns in the original SQL query. I found that the query contained two columns.
5. After that, I used a `UNION SELECT` statement with two text values (`abc` and `def`) to confirm that both columns accepted text.
6. Next, I used the `information_schema.tables` table to discover the database table names.
7. I found a table named `users_tvfeue`.
8. Then, I used `information_schema.columns` to identify the columns inside the users table.
9. I discovered three columns: `username_szsdhp`, `email`, and `password_khiyna`.
10. Finally, I used a `UNION SELECT` statement to retrieve usernames and passwords from the table and identify the administrator's login credentials.
    
Finding:

I found that the product category filter was vulnerable to SQL Injection. The application did not properly handle the input, allowing me to use a UNION attack to retrieve information from other database tables.


Evidence:
![Lab 1 - Before](Screenshots/lab1.png)

![Lab 1 - Solved](Screenshots/lab1solved.png)

### Lab 2: Stored XSS into Anchor `href` Attribute with Double Quotes HTML-Encoded

Objective: To execute JavaScript by injecting a payload into the Website field of the comment functionality.

Methodology:

1. First, I opened the lab and selected a blog post.
2. Then, I scrolled down to the comment section.
3. I found the comment form, which contained fields for the comment, name, email, and website.
4. I entered normal information in the comment and name fields.
5. In the Website field, I entered the payload `javascript:alert(1)`.
6. After that, I submitted the comment.
7. The comment was successfully stored on the website.
8. Finally, I clicked the comment author's name and an alert box appeared.

Finding:

I found that the website was vulnerable to Stored XSS because it did not properly prevent JavaScript from being executed through the author's link. The malicious input was stored in the application and executed when the author's name was clicked.


Evidence:

### Screenshots

![Lab 2](Screenshots/lab2done.png)

![Lab 2 - Solved](Screenshots/lab2solved.png)

### Lab 3: Reflected XSS in a JavaScript String with Angle Brackets HTML-Encoded
Objective: To execute JavaScript by breaking out of a JavaScript string in the search query tracking functionality.

Methodology:

1. First, I opened the lab and located the search functionality.
2. I entered a test word in the search box to generate a search request.
3. Then, I opened Burp Suite and checked the HTTP request and response.
4. I examined how the search input was reflected inside the JavaScript code.
5. I learned that the angle brackets were HTML-encoded, but the input was still reflected inside a JavaScript string.
6. The next step was to use a JavaScript payload to escape the string and execute the `alert()` function.

Finding:

The application reflected the search input inside a JavaScript string without properly preventing JavaScript string breakout. This could allow an attacker to execute JavaScript in the browser.

Evidence:

### Screenshots

![Lab 3](Screenshots/lab3.png)

![Lab 3 - Solved](Screenshots/lab3solved.png)


## 6. Conclusion

After working on these labs, I improved my understanding of SQL Injection and Cross-Site Scripting vulnerabilities.
I practiced using Burp Suite to capture and modify HTTP requests. I also learned how UNION attacks can be used to retrieve information from a database and how malicious JavaScript can be injected through stored and reflected user input.
Overall, these practical exercises helped me understand how common web application vulnerabilities work and why proper input handling and output encoding are important for website security.
