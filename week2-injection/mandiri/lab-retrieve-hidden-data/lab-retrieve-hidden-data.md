# Lab: SQL injection vulnerability in WHERE clause allowing retrieval of hidden data

This lab contains a SQL injection vulnerability in the product category filter. When the user selects a category, the application carries out a SQL query like the following:

`SELECT * FROM products WHERE category = 'Gifts' AND released = 1`

To solve the lab, perform a SQL injection attack that causes the application to display one or more unreleased products.

https://portswigger.net/web-security/sql-injection/lab-retrieve-hidden-data

## Step-by-step yang dicoba

1. Gunakan Burp Suite untuk mencegat dan mengubah permintaan yang menetapkan filter kategori produk.

2. Ubah parameter kategori, berikan nilai '+OR+1=1--
   ![alt text](image-1.png)

3. Kirimkan request, dan verifikasi bahwa respons sekarang berisi satu atau lebih produk yang belum dirilis.

## Hasil Solved

![alt text](image-2.png)
