# Short Response: Databases Checkpoint

Answer each question below in complete sentences. Aim for 3–5 sentences per answer — enough to show that you understand the concept, not just that you memorized a definition. Use the exact terms and concepts from the lessons, but write in your own words. Specific examples and analogies are encouraged.

---

## Question 1

What is the difference between **authentication** and **authorization**? Give a concrete example of how a user would encounter each in the context of a fullstack web application.

**Your answer:**
**Authentication** is the process of asking a user "Who are you?", in other words it wants to verify if you are in ownership or at least have access of whatever it is you want to get to. For example if you opened instagram on a brand new phone, you previously already made an account, so you go to log in, Instagram is going to authenticate you based on how you put in your password and username. Lets say you made a typo on the username field and didn't realize, you press Login and you get a error, this happened because Instagram wasn't able to verify who you were, in other words Instagram wasn't able to pinpoint an account with your username.

**Authorization** is more of a "What are you allowed to do?" type of question. Same as authentication its also another method to use in order to have a verifying process, but what it verifies is **clearance**. Following the Instagram example you fix your typo and login, and now you see someone with a private account you have never seen before began to follow you, you press on their website and you aren't allowed to view any of their posts, followers, or following lists. The reason why is because you don't have that authorization in order to view that accounts contents when you initially pressed on their account to access their page think of it as Instagram as a body guard stopping you from getting in the club because you are not on his list, the same way that happened Instagram stops you because you are not on the users permission list of people who are able to view their account.

---

## Question 2

Why should passwords **never** be stored as plaintext in a database? Explain what hashing is and its key properties that allow a server to verify a password without ever storing the original?

**Your answer:**
Passwords should **never** be stored as plaintext in a database because that makes them accessible to hackers/intruders who were able to hack into your database.

**Hashing** is the process of a transforming a text into a string that is computationally impossible to reverse. Its key properties are **one-way** hashing and **deterministic hashing**. When a server wants to verify a password without ever storing the original, it compares the input of the users hashed password to the hash that it has stored in the database in order to verify them.

---

## Question 3

Explain what it means when we say that "HTTP is stateless"? Explain why cookies are necessary in order to keep users logged-in across multiple sessions and how a server and a client work together to achieve this functionality.

**Your answer:**
What it means when it is said that an "HTTP is stateless" is that every request sent to the server is brand new every time because it keeps no memory of any previous request.

**Cookies** are necessary in order to keep users logged-in across multiple sessions, to be more specific **session cookies** are files that contain unique ID's on a user in order to remember every user that accesses that website. A server and a client work together to achieve this functionality where the server sets cookie session containing this unique identifier and sends it to the client(browser). The client then sends back the cookie to the server where it reads the identifier and uses it to look up in the database for that specific user ID.

## Question 4

A frontend can hide a "Delete Account" button from users who aren't logged in. Why isn't that enough to protect the `DELETE /api/users/:id` route on the server? What are the two layers of protection that the backend implements to protect against this?

**Your answer:**
The reason why the frontend is **not enough** to protect the `DELETE /api/users/:id` route on a server is because anyone has access to send requests directly to a server using the curl command line tool if they know how to do so. There is nothing in the frontend that can offer real security for your websites because it can be bypassed very easily.

The two layers of protection that the backend implements to protect against this is **authentication**(checks if you are logged in) and **authorization**(Verifies IDs if they match the route).

---

## Question 5

What is **SQL injection**? Explain what makes the code below unsafe, then describe how parameterized queries fix the problem.

```js
// Unsafe — never do this!
pool.query(`SELECT * FROM users WHERE username = '${username}'`);
```

**Your answer:**
An **SQL injection** is when SQL queries are inputted and executed by the database.

The reason why the code shown is unsafe is because it uses string interpolation meaning that if a user wanted to input a query then postgres is going to parse it as SQL and make it so the user is allowed to run SQL injections into your database, if you instead used placeholders like `$1` to make it a parameterized query then postgres is going to treat it as data and read it as a plain value.

---

## Question 6

What problem does the **`/api/auth/me`** endpoint pattern solve? When does the frontend call it and what does it return?

**Your answer:**
The `/api/auth/me` endpoint solves the problem of a user returning to the app after already being logged in. Without it, every time the page loads, the frontend wouldn't know if you have an active session or not.

The frontend calls it when the app first loads, and if a session cookie exists, the server then looks up the user by their session ID and returns their data. If there is no valid session, it returns a 401, meaning the the user is not logged in.

---
