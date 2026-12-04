# SecureTalk-Cryptographic-Chat-Application
A secure messaging application built using Python, Gradio, SQLite, and Cryptography.

## Features
1. Purple and white user interface
2. Shield branding
3. Home dashboard
4. User registration and login
5. New connection functionality
6. Saved connections list
7. Recent chats
8. Send and receive messages
9. Fernet encrypted message storage
10. PBKDF2 password hashing
11. Refresh chat and dashboard
12. Logout and security information

## Technologies Used
       Python
       Gradio
       SQLite
      Cryptography
      Google Colab

## Installation

1. Install the required libraries:
2. pip install -r requirements.txt
3. Project Execution
4. Open the uploaded Google Colab notebook and run the cells sequentially.

## Security Note
      This is an educational project. Messages are encrypted using Fernet, while passwords are hashed using PBKDF2. The encryption key is stored server-side,
      so this application does not provide true end-to-end encryption.
