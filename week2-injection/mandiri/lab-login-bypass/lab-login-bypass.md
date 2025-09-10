# Lab: SQL injection vulnerability allowing login bypass

This lab contains a SQL injection vulnerability in the login function.

To solve the lab, perform a SQL injection attack that logs in to the application as the `administrator` user.

https://portswigger.net/web-security/sql-injection/lab-login-bypass

1. Gunakan Burp Suite untuk mencegat dan mengubah permintaan login.
2. Ubah parameter `username` dengan nilai: `administrator'--`
   ![alt text](image-1.png)

## Hasil Solved:

![alt text](image.png)
