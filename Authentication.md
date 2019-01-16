# Authentication

#### Storing Passwords Securely 
NEVER USE PLAIN TEXT PASSWORDS
A better solution would be to store passwords in a one way hash. If it is impossible to undo the hash of the input  then theoretically passwords are safe. Hackers however have still found ways around that. 

The more users in a database the better for a hacker because it is likely that one of the entries has a simple password that will help the hacker decrypt all the passwords. 

Salt makes it harder for a hacker, but if they break into a system and you are using fixed-salt code then they will have access to it and your system won't be anymore secure with it. 

### Good Solution
BCrypt
* Bcrypt is slooooow. Not so slow that a user will notice when signing in, but slow enough that if a hacker wants to execute against a long list of passwords, it will take an unfeasibly long time.

* Bcrypt takes a log_rounds parameter which tells it how many times to execute that internal hash function


#### Link to lecture notes: 
https://www.evernote.com/l/AnmJ4B_BI45I2Z-0cP8sIwntCnZcshZBaq0