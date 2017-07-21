### Question 1: What is the difference between GET and POST request?
***




S.No | GET  | POST 
---- | ------------ | -----------
1 | We can use GET request to GET information from the server | We can use POST request to POST information to the server
2 | Usually GET requests are READ-ONLY | Usually POST requests are WRITE or UPDATE operations
3 | End user provided information will be appended to the URL as part of Query String and send to the server | End user provided information will be encapsulated in the request body and send to the server
4 | By using GET request we can only send Character data (ASCII) and we can't send Binary data like images, videos | By using POST request we can send both Binary and Character data to the server
5 | By using GET request we can only send limited amount of information and which is varied from browser to browser | By using POST request we can send huge amount of data to the server
6 | Security is less and hence we can't send sensitive information like Username, password etc | Security is more and hence we can send sensitive information like username, password etc
7 | Bookmarking of GET request is possible | Bookmarking of POST request is not possible
8 | Caching of GET request is possible | Caching of GET request is not possible
9 | GET request is Idempotent | Post request is not Idempotent
10 | GET request is safe |  POST request is not safe
11 | There are multiple ways to send GET request <br/><br/>a) Typing URL to the address bar and enter <br/>b) Clicking any hyperlink <br/>c) Submitting HTML FORM without METHOD attribute <br/>d) Submitting HTML FORM with METHOD attribute value as 'GET' | There is only one way to send POST request <br/><br/>a) Submitting HTML FORM with METHOD attribute value as 'POST'

#### References:

1. https://www.youtube.com/watch?v=E-Y5CeeYJxU&index=5&list=PLd3UqWTnYXOnQNQEp2X_FoVNXxSCNgGRP
2. https://www.youtube.com/watch?v=6h4nJI6lfqg&list=PLd3UqWTnYXOnQNQEp2X_FoVNXxSCNgGRP&index=6