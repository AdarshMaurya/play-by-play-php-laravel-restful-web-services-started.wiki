## Designing and Structuring a RESTful Service

### Chapter Overview

Hi everyone, welcome back to chapter two of this creating a RESTful service with Laravel tutorial. This chapter will be all about designing and structuring a RESTful service, because before you actually start writing any code, it's crucial to have a blueprint laying out your RESTful service. 

The question of course is how do you derive this final blueprint? 

And in this chapter I'll get through four very important considerations, which will help you create this layout. 

The first topic is about `decomposing your service`, which means thinking about all the tiny pieces which make up your service, and in the end, which will be, in the case of a RESTful service, your API endpoints, and therefore the very basis of your structure. 

The next topic is about `data formats and when to use them`. It is not limited to how your data should be structured or stored, but it also considers the questions, which data your API endpoints will need to function correctly, as well as the kind of data the user should get as a response when accessing certain API endpoints. 

The third topic is all about `HTTP methods`, which methods exist, and how you choose to the right method for your API endpoint or route. 

The chapter will be wrapped up by having a look at `route protection` and `URL styling`. After this, you should be able to determine why some routes might be protection worthy, and how you come to that conclusion, as well as how URLs should be styled in a RESTful service to meet certain needs, and to make it very useable.

## Deriving API Endpoints

### Decomposing your service

Let's dive into the first topic, decomposing our service. As I explained, it's important to decompose your service to get a clear idea which API endpoints you need to implement to provide the desired functionality to your users. 

To get into the thought process of decomposing, let's take a step back and compare our service with a computer. A computer, of course, allows users to handle tasks digitally, whereas our RESTful service might expose various services via an API to be used by other, well, applications via the command line, by all kinds of clients. To get an idea of the components needed in our computer, and those components are comparable with API endpoints in our service because they define the functionality the final product will offer, I'll start by having a look at the usage of the product, and the usage of this computer here might be that we use it in the office mainly for word processing, spreadsheets, or presentations. Alternatively, we might use it for video editing. Now these two usages are vastly different, and they need different components. Now in the case of the computer, let's have a look at the orange case, the office machine. We, of course, need a chip, a hard drive, and some memory. We do need the same components when we're talking about video editing, but in a much stronger form, more powerful. We need a stronger chip, a certainly much bigger hard drive, and more memory. Therefore the choice of the right components is really crucial, and if our goal is to create a computer suited for video editing, we have to think about the configuration needed, and each component which might be necessary to make this a good video editing component. For example, this might include using an SSD hard drive instead of a normal one. 

If we now have a look at our service, again, the usage might vary. We might have a Google Maps-like service, or a calendar, or a meeting scheduler service. Of course, these two services make up a totally different product even though in the end both run on a server, and have an API, which is exposed to us. 

In the case of Google Maps, for example, we'd expect the components to be a search API endpoint, which allows us to pass and coordinate and get back a street name, or something like this. We also want a navigation API endpoint, as well as maybe the possibility to annotate certain map positions. 

Of course, these components, or API endpoints, vary if we're looking at a meeting scheduler. Here it would be great if we could create meetings, and it would certainly be helpful if users are able to sign in, or sign out of meetings. 

And as you can see by decomposing it, and thinking about the key features, which make up our product for the desired usage, I'm able to derive the API endpoints. And as you probably saw, it is actually really helpful to paraphrase the needs you have here.

## Demo: Deriving API Endpoints

To transfer this into a real project, let's have a look at the demo I will show you throughout this tutorial. First, here's a verbal description. 

In this demo, in this RESTful service we will build together throughout this tutorial:

**Meeting Scheduler API**

Users should be able to `create`, `update`, and `delete` meetings, and `other users` should be able to `register` and `unregister` for any `created meeting`. Lastly, you should also have the possibility to `retrieve data about all meetings`, just a list of meetings, and data about an `individual meeting`, so some information even though you might not be registered for it. 

I think this is a pretty concise description of a basic meeting scheduler API, a service which you could really use, and which offers the core features such a meeting scheduler should have. I want to think about the API endpoints I really need. So the finished product is this `meeting scheduler`. 

The first set of API endpoints, which makes sense in my opinion, are the endpoints to `create`, `update`, and `delete` a meeting. Because this is what I would expect from such a service, and as it was written down on the slide before this is what each user should be able to do. 

The next section of necessary API endpoints is probably about `user registration`, because what's the worth of our meeting scheduler if you can create meetings, but not register for it? Probably not that high, right? So in order to increase that worth a little bit, it makes sense to have two additional API endpoints, one for `registering` for a meeting, and of course one for `unregistering` because our plans might change and we no longer want to attend this meeting. 

Now for all these five API endpoints to really work, we also need users, right? So we need an API endpoint to `create a user`, so that we actually have someone to create, update, and delete meetings, as well as other users to register or unregister for it. 

Finally, I can think of two more API endpoints which make sense, and which were written down on the previous slide, `getting a list of all meetings` and `data about individual meetings`, because you probably want to be able to have a peek or a look at a certain meeting before you register, and these API endpoints give you this chance. I think that is a good API, and it is the API that we will build throughout this tutorial.

## Requests & Responses

Once it is clear which API endpoints a service needs, the question is, which data would each endpoint expect to work correctly and how should this data be sent, in which format? 

I want to take a step back here too and look at the basics again. We have a client and a server. 

The client sends a `REQUEST` to the server, and the server on its side will send back a `RESPONSE`, and of course, this `RESPONSE` will depend upon the `REQUEST`, and then what the server can do with this `REQUEST`, or the data sent with such a `REQUEST`. 

To make this a little bit less abstract, let's say the client is a browser, or mobile app, or just command line where you're issuing some commands and accessing some RESTful URLs. 

And on the server, you have a RESTful service. 
For example, Google Maps service, or any maps service. 

Well, in this case you might send a `POSITION` from client, some `coordinates`, because, well, the client expects to get something back, and where the server will need such `coordinates`. This something back might be a `street name`. 

Well, the server can only give us a `street name` if he gets the `coordinates` in a format the server expects it to get, and also send with an `HTTP request` the server expects it to get. 

The question though is which data format is a good format to send it? `REQUEST`(e.g Position),`RESPONSE`(e.g Street Name)

Obviously, this is something the server will tell you, or in the documentation you will probably find it, but you as the designer of such a service, how do you choose the data format?

### Data Formats

Let's have a look at some possible data formats, the first one being `XML`. Now XML, as you can see, is pretty well structured. It allows us to create complex data structures, it's pretty descriptive, we as a human can easily read it. And the good thing is a computer can also parse it pretty well, because of the node structure. So XML is definitely an interesting format for sending data. 

A kind of similar format is `JSON`, for `Java Script Object Notation`. It looks a bit similar, it does not have the coordinates node or text, but it does have the X and Y text, but in this case, of course in the form or a JavaScript object where we simply have two fields, one X and one Y, and then the appropriate value. This is also a great structure, it allows us to create complex structures too, even though we have less text, but this less text thing is something good. Because now, yes we as a human can certainly quickly read XML, at least in this example here, but this JSON format is also pretty readable, but it's very low parsable since it's well-structured. 

Another example would be a `comma-separated` list. Now, this is certainly short, we'd have a small file size, only two numbers separated by a comma, but it has some issues. For one thing we could mix it up when sending data, well, probably not the biggest danger out there, but it could happen. Also you might have some internationalization issues if countries like Germany, where I live in(a joke), we have a comma as a decimal separator, not dots, and therefore this might lead to a wrong format being sent unintentionally, and so on. Additionally, it's harder to read, and yes it is parsable, but it has its limitations, especially if we come to more complex structures, because we can't really depict any complex structures here. So this is probably not the best format. 

Similar thing is true for `plain text`. Here we can describe whatever we want because, well, we can write whatever we want. Okay, that's a great thing. But, on the other hand this is very hard to use as we don't have a specific structure provided. Each request might have a different look, or a different structure, and therefore it's hard to parse for the computer. So, while it's well readable for us humans, it is certainly not the way we would send any complex data to a server. 

The same is true for `HTML`. This might look more structured because we got all these HTML tags in there, but it really isn't. We wouldn't know if we need a div tag, or a span tag, or anything else, and so in the end it really is just the same as plain text even though it looks more structured. It is hard to parse, and this is because it has no clear structure, and no, probably not the best. Additionally it also has a lot of characters for something that is not even clear at the end.

The last data format, which you will probably see being sent to RESTful services is, well, just a `file`, like an image, because if you think about Dropbox for example, you might not actually need to parse data you are getting sent, you might just want to store it somewhere, and of course, any kind of file could be sent to such a RESTful service. 

So in the end we have two winners, so to say. The file is, well, kind of to be seen separate anyway, but `JSON` is probably the best choice amongst all the other data structures or data formats, and you will see it being used a lot for RESTful services. 

The reason is that it allows us to create complex structures, while at the same time maintaining a small file size, which really is key because you want to keep your files as small as possible. This is a great thing when sending data over the internet, you want to keep your things small, and therefore it is a good choice for RESTful services to send descriptive data, or data structures as JSON, and of course if the goal is to store some image or something like this you would send it as a file.

### Demo: Structuring Request & Response Data (1/2)

Let's have a look at the demo of this tutorial. Here are the API endpoints identified for this project. 
```
1. Create Meeting
2. Update Meeting
3. Delete Meeting

4. Register for Meeting
5. Unregister from Meeting
6. Create User

7. Get List of all Meetings
8. Get Data about individual Meeting
```
And now the question is which endpoint would expect which data, and which data would be sent back as a response? Well, that has been a lot of which's and data's, let's have a closer look. 

I'll start with the first three API endpoints, about creating, updating, and deleting meetings. The way I derive the data needed is, of course, by thinking about how such a meeting would be stored in the database on the server, and also, what you would expect as an answer to get back. 

```
<--- request
---> response              
 ---------------- <--- Title, Description, Time, User ID
| Create Meeting |
 ---------------- ---> Message, Summary, Meeting URL, Participants
```

Now the meeting would be stored, and this is a pure example I came up here with for this service for this demo, with a `Title`, a `Description`, and certainly a `Time`, which should be a date time, so date and time combined. Especially this time is pretty important for a meeting, and I also think, well, a title and a description makes sense. This looks like a very basic, but solid setup of such a meeting. Additionally, a `User ID` is certainly important because we want to know the user who created this meeting, and this user should already be associated with this meeting and be its first participant. Now, while this is what makes sense to be sent to the server. 

Now the question is, what should the server send back? I definitely want to know if the creation of the meeting was successful, so a short `Message` makes sense. A message which simply tells us, meeting successfully created, or if an error occurred, and so on. Additionally, it makes sense to get a `Summary` upon creation, just a summary about the data we sent, and as it is now stored in the database, including the `Meeting ID`, which was created. 

The next thing is an interesting one, the `Meeting URL`. 
> Now this is something which is often left out in RESTful services, but it really is a key part in the definition of a RESTful service, that these API endpoints should kind of provide us a navigation through this whole service. So here, when we create a meeting it definitely makes sense that we get back as an answer, well, the URL to the API endpoint which allows us to inspect this individual meeting, the meeting we just created, that green Get route if you think about this API endpoint slide. 

As I just said, oftentimes you won't see this functionality in RESTful services, but it will greatly enhance usability, and it will allow you to just see which options you have where which other requests might make sense. Therefore, throughout this application my goal is to provide these links wherever it makes sense, and just to give you an impression how to structure this, and which links to provide. 

Now when updating a meeting, pretty much the same information as for the creation is needed, but one extra parameter is necessary. 
```
<--- request
---> response         
 ---------------- <--- Title, Description, Time, MeetingId, UserId
| Update Meeting |
 ----------------  ---> Message, Summary, Meeting URL, Participants
```
The `Meeting ID` of course, because we definitely need to know which meeting to update. So, that is something which should get passed to that API endpoint. The answer, on the other hand, will be the same, just a summary, a message, the URL to the individual meeting, and a list of all participants. 

```
<--- request
---> response
 ---------------- <--- Meeting ID, ID
| Delete Meeting |
 ---------------- ---> Message
```
If the goal is to delete a meeting, this API endpoint will certainly require a Meeting ID and a User ID. I'd expect to get back a message there to see if this was successful or not. 

So these are the first three API endpoints, and how you think about the data needed there, and the data sent back as a response.

### Demo: Structuring Request & Response Data (2/2)

Let's have a look at the next API endpoints. 
```
UserID, MeetingID --->|Register for Meeting|---> Message, User Info, Meeting Info, Unregistration Link

UserID, MeetingID ---> |Unregister from Meeting| ---> Message, User Info, Meeting Info, Registration Link

First Name, Last Name, E-Mail, Password ---> |Create User| ---> Message, Summary  
```

If we want to `register for a meeting`, it makes sense to get the `User ID` and the `Meeting ID`, because we need to know whom to register for what. And a good answer would contain, again, a `message` with success or errors, as well as `user information` and `meeting information`. So, which users signed up for which meeting, just detailed information. Now a good link here would be an `unregistration link` to directly see which API endpoint to use to `unregister` from this meeting.

 That leads us to the next API endpoint, which handles exactly this case. Again, this will need a `User ID` and a `Meeting ID`, and it will basically send back the same response, but this time with a `registration link`, if we, well, want to register again. 

To be able to actually do any of these prior endpoints, or to access them, we need `users`, and such a user might make sense to be created with a `first name`, a `last name`, an `email`, and a `password`. And upon the creation of this user, it's again great to get back a `message` and a `short summary` about this user including its `User ID`, which in turn is absolutely necessary to do anything with our service, 

Except for the next two API endpoints, getting data, 
`getting a list of all meetings`, and `data about an individual meeting`. 
```
(no data) ---> |**Get List of all Meetings**| ---> Meetings Info, Links to individual Meetings

MeetingID ---> |**Get Data about Individual Meeting**| --> Meeting Info, Link to List of Meetings
```
If the goal is to get a `list of all meetings`, no data needs to be sent during my opinion, because while we don't need a `Meeting ID`, we want to get all meetings anyway. We don't need a `User ID` because it's not dependent on the user, sure you might set up a filter to get all the meetings a user is registered in, but that's not something this example will contain. Therefore, this route will simply expect no data to be sent to it. And that is perfectly fine, you don't need to send data to your RESTful service or to your API endpoints. As a result, this API endpoint should get us back a `list of all meetings` with information, and each `meeting` object in this list should also contain a `link` to this `individual meeting` if you only want to see the information of this meeting, 

Which leads to the final API endpoint here. This route requires a `Meeting ID`, because we only want to get data about one meeting, and it will send back `information about this meeting`, as well as, in my opinion makes sense, `a link to get a list of all meetings` again, so the first green route. 

With this it should be clear which data each API endpoint needs, how these needs were derived basically from the functionality we expect from this service, and which format will we choose, as I said all data will be sent as JSON.

## HTTP Method Assignment

Now that it is clear which data each API endpoint needs, and how this data is sent in which format, the question is which HTTP method is used? Because as we build a RESTful service, all requests will be sent via HTTP, and no matter if the request is sent from our Angular 2 application, or our iOS app, it will send such an HTTP request in the end. To actually choose a correct HTTP request, it's first important to know which `HTTP methods` exist. Here is a list of the most important methods we will need for creation of a RESTful service.
``` 
1. GET : Retrieve a resource
2. POST : Add a resource
3. PUT : Replace a resource
4. PATCH : Update parts of a resource
5. DELETE : Remove a resource
```
There are others, but those are not important here, and you will very, very rarely need them, if at all in the field of creation of a RESTful service. So here, 

I got a GET request, this is a great resource if the goal is to retrieve data from the server. So not to create data, or change it, or delete it, only to GET a resource. 

The POST request on the other hand, is great if the goal is to add a resource. So, if you want to, let's say create an entry in the database, it probably makes sense to send respective data with a POST HTTP method. 

If the goal is not to create something new, but instead change something, there are two options from which to choose. The first possible HTTP method is the PUT method, which replaces a complete resource. And this is important, the whole resource is replaced, so no new resource is created, but all the fields are overwritten, a complete resource is overwritten. If this is the goal, a PUT request is a great choice. If the goal is to only update parts of a resource, like let's say only one field in a database entry, like the name of a user, but not the other fields, then a PATCH request is a good choice, because this request is defined for this use case, if parts of a resource should be replaced, but not the complete resource. 

Finally, the DELETE request is of course a great choice if the goal is to delete a resource on the server. I've got a summary of what I just explained, and I think a good comprehension is always to compare the HTTP methods here with the database method, which should be triggered upon a call of an API endpoint with this HTTP method. 

```
 -------------------------------------------
| Database Method | HTTP Method             |
 -------------------------------------------
| GET data from database | GET Request      |
 -------------------------------------------
| INSERT data into database | POST Request  |
 -------------------------------------------
| UPDATE data in database by | PUT Request  |
| OVERWRITING old records    |              |
 -------------------------------------------
| UPDATE data in database by |              |
| OVERWRITING FILEDS of old  |PATCH Request |
| records                    |              |
 -------------------------------------------
| DELETE data in database | DELETE Request  |
 -------------------------------------------
```
So here for example, as I just explained, 

If the goal is to get some data from the database, a `GET` request is a great choice. 

Inserting data is, well, done with a `POST` request,

Updating depends upon, well, the choice if the goal is to override a resource or only parts of a resource. Depending on this choice, either a `PUT` or a `PATCH` request is a good thing. 

And finally for the deletion of data in the database, a `DELETE` HTTP request is a good choice. 

With all that being said, please keep in mind, the HTTP method chosen does not limit your possible actions on the server or with your database. You might very well leave the resource in the database after receiving a GET request. However, the mapping laid out in this tutorial shows a semantically correct way to use HTTP methods for requests triggering certain actions.

## Demo: HTTP Method Assignment

Let's see this in action. Back on the topic with all the API endpoints, 
```
1. Create Meeting - POST
2. Update Meeting - PUT/PATCH. PATCH(Replace some field, not all the resource) is better here for us.
3. Delete Meeting - DELETE

4. Register for Meeting - POST
5. Unregister from Meeting - DELETE
6. Create User - POST

7. Get List of all Meetings - GET
8. Get Data about individual Meeting - GET
```

the goal now is to assign the right HTTP method to each endpoint. Here's your chance to pause reading and try this out on your own. 

Okay, so let's see if we have the same assignments. 

I think the first one, creating a meeting, is pretty straightforward. If something is created on the server, nothing is deleted or updated, and our primary goal is not only to get a resource, but to store one on the server, it is a clear POST request. 

The next route is more interesting, updating a meeting. Well, as I explained in the last video we could either use a PUT or a PATCH request here. The question is which one is more appropriate here? Well, you could go either way, but I will go with a PATCH request, because I don't think you need to replace the complete resource each time. And as a side note, replacing the complete resource is pretty difficult in Laravel, because by default our database entries will have automatic time stamps, and of course they also have an ID, which we don't want to change probably, because that would mix up and mess up all our registrations. Therefore, we would have to kind of sort out which fields to keep, and that again would be more like a PATCH request than a PUT request. So I think a PATCH request is the right choice here. 

Deleting a meeting should be pretty straightforward since, well, we're deleting a resource on the server, which makes this a clear DELETE request. 

The registration of a meeting is again an interesting one. I think we can think of a registration like the creation of a resource on the server. Because as we have a many-to-many relation between meetings and users, we're actually creating a new resource disconnection, a pivot table, therefore this is a POST request. 

And on the other hand, if we unregister from a meeting, we're deleting this connection. This makes this a DELETE HTTP request, in my opinion. 

Upon user creation we're, again, creating something new in the server, we're not deleting or updating anything, and we're not getting a resource, so this is a POST request again. 

And the two green routes are clear GET requests, since no data is stored, updated, or deleted on the server, but instead we fetch some data from the server, and retrieve it to the client.

## Route Protection

To wrap this chapter up, I'll now have a look at the decision of route protection, which routes to protect, and at URL styling and why this is important. 

Let's start with route protection. Here are all our API endpoints. 
```
1. Create Meeting - POST
2. Update Meeting - PUT/PATCH. PATCH(Replace some field, not all the resource) is better here for us.
3. Delete Meeting - DELETE

4. Register for Meeting - POST
5. Unregister from Meeting - DELETE
6. Create User - POST

7. Get List of all Meetings - GET
8. Get Data about individual Meeting - GET
```

And now the question is, which ones of these are sensible, and should only be available to some kind of authenticated users?
```
1. Create Meeting - POST
2. Update Meeting - PUT/PATCH. PATCH(Replace some field, not all the resource) is better here for us.
3. Delete Meeting - DELETE

4. Register for Meeting - POST
5. Unregister from Meeting - DELETE
```

In my opinion these routes here are, because all these routes depend upon the existence of users, and I don't want any external people who are not registered to be able to send random requests with random User IDs, and sign up users of this service randomly on their own. 

Yes, it will be able in this service here, to sign up other people for meetings, to register other people for meetings, and this is on purpose, but I think unauthenticated users should not be able to do this. Therefore, it seems fine to me to protect these routes. 

```
7. Get List of all Meetings - GET
8. Get Data about individual Meeting - GET
```
The two GET routes don't need to be protected because I don't think the information here is sensible, and therefore for me it's fine if everyone can access this. of course in your applications, this might differ, and you might have very sensible GET routes, and this might need authentication too. 

Finally, the user creation should, of course, never be an authenticated route because otherwise no one would be able to sign up if you needed to be signed in to do this, right? So, this certainly is not a protected route. 
```
8. User Signin - POST
```
For all this to work we need one extra route, and this actually is not a `protected route`, even though it is red, I just want to highlight it, `a User Signin route`. 

Until now we only got this `create user route`, but we don't want to create a new user every time we want to access a sensible part of this application. Indeed this new user, this `create user` route, won't actually authenticate us, we need to do this by calling a separate `signin` API endpoint, which will give us some kind of way of `identifying` and `authenticating` in future requests. And as `authentication` is a very important topic, I have a separate chapter about it, where I will go into much more detail, and teach you how to implement authentication in your RESTful service. Indeed we will actually do this together in the RESTful service we will build throughout this tutorial.

## API Endpoints URL Styling

The last part here is URL styling. Why is URL styling important to begin with?

```
1. Expressive - Clear idea of accessed resource or action
2. Updatable - Easy usage of multiple version
3. Intuitive Navigation - Allows inference of other endpoints
``` 

URLs leading to API endpoints should be expressive. They should be expressive to allow us as a user to know what will happen when we access this route. Sure we can read documentation, but it's a good thing to infer this from the route itself, or from the URL itself. 

Additionally, a good URL styling will make our service updatable. As a user we will be able to see which version we are using, and as the creator of this service we can easily roll out new versions without breaking the old ones. We don't have to come up with creative new route URLs, which might be kind of wrong, we can simply prepend a certain version number, and users are free to choose. With this we are able to roll out new features, which might change certain routes, or the data certain API required without breaking all the applications using the older version of our service. 

Finally, a good URL styling provides an intuitive navigation. We should be able to infer from the URL we just sent a request to, which other requests we might be able to send, or which other URLs we have to use for other requests. For example, if we just got back data about a meeting, it would be great if we could already have an idea how we would create a new meeting, and which URL would be needed for this. 

Here's a comparison with three example routes, and imagine you would be able to send GET, POST, and all the other HTTP requests to these routes. 

```
 ------------------------------------------------------------------------
| URL Styles             | Expressive | Updatable | Navigation|
|------------------------------------------------------------------------
| 1. /api/meeting/get/5  | Yes        | No        | Yes
| 2. /api/meeting/5      | Yes        | No        | Yes
| 3. /api/v1/meeting/5   | Yes        | No        | Yes
 -------------------------------------------------------------------------
```

The first version here, api/meeting/get/5, is very expressive of course. We've got a pretty clear idea that if we send a GET request to this route, we'd probably get back information about the meeting with the ID 5; however, it is not updatable because there is no version number in this route, and this will probably be a problem. If we as the creator of the service want to update our application, we would need to add something to this route, which will probably make it less expressive. Is it navigable? Not really, because what happens if we strip out the GET and just have meeting/5, does this still work? If we want to create a new meeting, do we have to call api/meeting/post or api/meeting/create, or just api/meeting? It's not really clear, and therefore this can be improved. The second example is also expressive. I think we can still agree on that if we sent a GET request to this route, we would expect to get back information about the meeting with the ID 5. It is updatable? Not really, we still have no version number here. However, navigation wise it was improved. I think it's easy to imagine that we can also send a POST request to api/meeting, and create a new meeting with the appropriate data attached to that request. So this is certainly a step in the right direction. To get to the last option here, this is of course the winner. Here we got, still an expressive route as it is pretty much the same URL as the second example, but it is improved by having a version number, and this allows us to update this route. We can easily create a new server, or a new API endpoint, and just use v2 in the middle here, and now our users would be able to make the switch, or use the old service if they prefer to do this. So that is definitely a great thing.

## Chapter Summary

To sum all this up, here is a slide with the final structure of the service we are going to build throughout this tutorial.

This table will act as a blueprint, and this will exactly be what we will build in the next chapter in Laravel. 

```
--> - Request
<-- - Response
RED - Authentication required
BLUE - No Authentication required

1. Create Meeting - RED - POST --> Title, Description, Time, UserID <-- Message, Summary, URL, Users /api/v1/meeting
2. Update Meeting - RED - PATCH --> Meeting Data, UserID, MeetingID <-- Message, Summary, URL, User /api/v1/meeting
3. Delete Meeting - RED - DELETE --> MeetingID, UserID <-- 
 Message /api/v1/meeting

4. Register - RED - POST -->UserID, MeetingID <-- Message, User, Meeting URL /api/v1/meeting/registration
5. Unregister - RED - DELETE --> Name, E-mail, Password <--Message, User, Meeting URL /api/v1/meeting/user

6. Create User - BLUE - POST --> Name, E-mail, Password <-- Message, User, MeetingURL /api/v1/meeting/user
7. Get List of all Meetings - BLUE - GET  -->(null) <-- List of Meetings, URL /api/v1/meeting
8. Get Meeting - BLUE - GET --> MeetingID <-- MeetingInfo, URL /api/v1/meeting
9. User Signin - BLUE - POST --> Email, Password <-- ??? /api/v1/user/signin

```
You can see all the API endpoints derived throughout this chapter, and if they should be authenticated, red, or not, blue. So all the blue routes will be accessible by everyone. Additionally you can see which data should be sent to each endpoint, as well as which data should be sent back with a response. Finally, you can also see the URL, which will be used in this project, and how we will set it up. I want to point your direction to the bottom right, to the User Signin. There you can see that the response data is three question marks. Of course we will send something back here, but that is strongly related to how we authenticate users, and I don't want to spoil the fun here, therefore, this will be shown in the very last chapter of this tutorial. 

To sum this chapter up, you learned that:

> 1. Decomposing your service is a great way to identify the API endpoints you need and to structure your service. 

> 2. You also were able to see that request and response data structure depends on the API endpoint, and we have to think about what should actually happen when we call, or when we send the request to a certain endpoint, and which data do we need for this to happen. Additionally, what kind of data would we as a user need to have a comfortable-to-use service here? 

> 3. You also learned that the data is best transmitted as JSON, due to its small file size and the ability to depict complex structures. of course, if the goal is to store some file on the server, it is perfectly fine to send an image, or any other file, to a request as well. 

> 4. Route protection allows us to implement user-dependent features, because we can actually create services holding sensible information, or doing all kinds of things, which could be messed up by trolls, or just users who want to annoy users of our service. It allows us to create a service, which actually depends on users creating content like meetings and signing up for these meetings. 

> 5. Finally, URL styling is very important. Not only for maintenance of the service, though this is a very important part, especially when it comes to upgrading or updating, but also for your user, which really has a greater experience if it's clear what your routes do, or your API endpoints do, and how your general structure looks like.