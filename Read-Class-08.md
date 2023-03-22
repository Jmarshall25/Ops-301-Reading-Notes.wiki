# Computer Network AAA


1. Explain each of the three A’s as you would to a non-technical family member. Use an analogy or a story.

* Authentication: who you are
* Authorization: what you can do
* Accounting: what you are doing

2. What should the administrator do if the ACS server fails to authenticate a user during AAA implementation?

* The administrator should mention using the local database of the device as a backup, in the method list, to implement AAA.

3. What is the role of the NAS in the AAA implementation using an ACS server? Use a diagram.

* The NAS sends authentication requests to the ACS server and the server takes the decision to allow the user to access the network resource or not according to the credentials provided by the user. 


# RADIUS


1. What are the benefits of using RADIUS for authentication and authorization?

* The client is responsible for everything in the request.

2. What is RADIUS and what does it stand for?

* Remote Authentication Dial-In User Service. RADIUS is a client-server protocol and software that enables remote access servers to communicate with a central server to authenticate dial-in users and authorize their access to the requested system or service.

3. Research: What encryption algorithms does RADIUS use?

* The encryption mechanism is MD5 XORing with a shared secret.


[AAA](https://www.geeksforgeeks.org/computer-network-aaa-authentication-authorization-and-accounting/)

[RADIUS](https://wiki.freeradius.org/guide/Concepts)

[What is RADIUS](https://www.techtarget.com/searchsecurity/definition/RADIUS)

[RADIUS Encryption](https://docs.oracle.com/cd/E19957-01/805-6061/archi-19/index.html)

