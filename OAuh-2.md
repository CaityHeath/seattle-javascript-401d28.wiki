### OAuth Roles

#### "Client"
The application that wants to gain access to the user's account by requesting permission. 

#### "Resource Server"
The server used to access the user's information

#### The Authorization Server
This server presents an interface where the user can approve or deny the request. "would you like to sign in with yur github credentials?"

#### "Resource Owner"
The person giving access to their account

## Before you can even begin to make a OAuth request you will need the following
* **Redirect URIs**
* **Client Id and Secret** The Id is used to build login Urls and the secret is kept confidential. 

### 4 Step Process
1. When a request to login to an OAuth service is sent a pop up menu appears, the user agrees and logs into their account 
2. A request code is sent to the auth-server. 
3. A request which contains the code is sent to the Token Server, the Token Server responds with the token. 
4. A request header is sent to the the "Service" api with the token and query in the header. The Service responds with an object containing the data requested.  


