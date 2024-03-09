If we have a valid scenario, where a Web APP UI deployed on a server is trying to communicate with a REST service deployed on
another server, then these kind of communications we can allow with the help of @CrossOrigin annotation. @CrossOrigin allows
clients from any domain to consume the API.

# 1st Method
@CrossOrigin annotation can be mentioned on top of a class or method like mentioned below,

@CrossOrigin(origins = "http://localhost:4200") / / Will allow on specified domain

@CrossOrigin(origins = "*") / / Will allow any domain

# 2nd Method

Instead of mentioning @CrossOrigin annotation on all the controllers inside our web app, we can define CORS related configurations
globally using Spring Security like shown below,

<img width="768" alt="Screenshot 2024-03-09 at 1 05 13 PM" src="https://github.com/yahianurhussien/spring-security-ex/assets/44750233/82fb38dd-8971-419a-849c-8819141f0627">


