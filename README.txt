PDF Protection Tool Project
===========================

This project demonstrates how to protect a PDF file with a password using Python.

Files included:
---------------
1. pdf_protector.py -> Main script for password protecting PDFs
2. sample.pdf       -> A sample PDF to test with
3. README.txt       -> Instructions

Requirements:
-------------
- Python 3.x
- PyPDF2 library (install via pip)

    pip install PyPDF2

Usage:
------
Run the script from the terminal or command prompt:

    python pdf_protector.py sample.pdf protected.pdf mypassword123

This will generate 'protected.pdf' which is password protected with 'mypassword123'.

How it works:
-------------
1. The script reads the input PDF file.
2. Copies all pages to a new PdfWriter object.
3. Applies password encryption.
4. Writes the result to the output PDF file.

