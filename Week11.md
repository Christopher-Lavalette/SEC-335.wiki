<img width="1663" height="867" alt="image" src="https://github.com/user-attachments/assets/e4e51f6b-9b48-4424-8dfd-94286e878e55" />
Screenshot showing BurpSuite intercepting the http request to lab target at http://192.168.77.80.

Part 2:
<img width="1623" height="904" alt="image" src="https://github.com/user-attachments/assets/2221105d-7c49-437f-823b-654eb1f9c07c" />
Screenshot showing `/install-notes.txt` a document with information for logging into the billing operations manager, support suppervisor, and database. 

Both the billing operations manager and support supervisor are able to be logged into using admin login with the credentials found in `/install-notes.txt` 

`billing operations manager : a.deshmukh@electra.lab / admin123 `
`support supervisor : v.malone@electra.lab / trustno1 `

This leaves the database account for later testing. It is possible that similar to the two admin/login accounts with their credentials still the same, the database account will likely remain with the same credentials as well. 

It is also important to note that once signed into an admin account, using the staff login button does not work, and it seems that functionally it is not possible to log out of an account. 

<img width="1169" height="484" alt="image" src="https://github.com/user-attachments/assets/c3ea3163-c8fb-4e6d-a05c-fa7429a67903" />

Screenshot showing `robots.txt` a file that is for telling web scrappers and automated search engines to ignore the `/uploads/`, `/backup/`, and `/install-notes.txt` webpages. 


<img width="1858" height="1114" alt="image" src="https://github.com/user-attachments/assets/783f15f1-81fe-4a05-b31d-bbeabca3a9e1" />

Screenshot showing the Swift_TransportException (530) webpage that appears from `/password/reset` at `/password/email` once an accepted email is entered into the password reset. 