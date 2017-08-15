Why Online collaboration
	Online collaboration lets a group of people work together in real-time over the Internet. Those engaged in online collaboration can work together on word processor documents, Power Point presentations and even for brainstorming, all without needing to be in the same room at the same time.
	This tool can help a team to accomplish its goals.
Key features in an Online Collaboration
	Easy to use
	Secure when use (Means anyone who is not invited to your workplace can’t see the documents that you are working on)
	Interact between Student, Faculty and Admin
	Online Job Portal for Student
	Online interaction via forums, Blogs and Comments, Like
	Perfect way to diminish the distance between Faculty, Admin and Student as they can work together on the same workspace
Project Description
This is a website application for writing blogs, chatting with friends, searching jobs, searching events and join in forum
Project Scope
	Website application for writing blogs, chatting with friends, searching jobs, searching events and join in forum
	Consists interactive interfaces to access different blogs, forum, jobs, events
	Interfaces will enable to search blogs, events, jobs, friends
System Requirements for Project
Software
	HTML5, CSS, Bootstrap
	AngularJS, JavaScript, jQuery, JSON, SockJS, STOMP
	Java, Spring MVC, Hibernate, WEbSocket
	Oracle Database
Hardware
	Min Processor Require - Intel Core i3
	Installed Memory (RAM) – At least 4.00GB
	System Type – 64 bit OS, x64 based processor
	Network - Internet
 High-Level Requirements
 
This system includes the following:
	Ability to allow both internal and external users to access the application without downloading any software
	Ability to interface with the existing database application
	Ability to incorporate automated routing and notifications based on business rules (optional)
Deliverables
	Admin User will be able to insert, activate, update and remove blogs, jobs, events, forums.
	User will be able to view blogs, friends, jobs, events, forums
	User will be able to upload profile picture
	Admin will activate user after registration process
	User and Admin can chat with online friends
	User can join events, apply for job, join forum, write to forum, write blogs
 
Landing Page:
 
Registration Page: 
Login Page: 
Post Blog Page after Admin Login:  
Blog with Comment Page:  
Post Form in Admin Login 
Admin Management Page 
Profile Page: 
My Friend:  
Available Jobs in User Login:  
 
Angular JS and Controller Working Questions
1.	Which code is responsible to check authentication and routing a page in Angular JS?
// route which requires the user to be logged in and have the 'Admin' or 'User' permission
    $routeProvider.when('/admin/users', {
        controller: 'userListCtrl',
        templateUrl: 'PathOfHtmlPage.html',
        access: {
            requiresLogin: true,
            requiredPermissions: ['Admin', 'User']
        });
2.	How user authentication flow work in your project?
In my project Login button call login () method from C_user/UserController.js file
self.login= function () is calling self.authenticate($scope.user) method.
data-ng-model = "user.attributeName" in login.html is responsible to assign values in userController Object Attributes.
Authenticate function of UserController.js will call UserService.js Authenticate function which will authenticate user data from backend and database
According to response status code, request and response route to corresponding url.
3.	Pages in project which are authenticated services/pages in your project?
Code available in js/app.js
For users: '/myProfile','myFriends','pendingRequests','sentRequests','/upload','/viewUsers','/addBlogs','/addForum','/viewProfile','/viewBlog','/viewForum','/viewForums'
For Admin: /admin','/manageUsers','/manageJobs','/manageEvents','/manageForums','/manageBlogs','/addEvents','/addJobs','/jred','/ered','/appliedJobs'
4.	What are web services?
A web service is a software system designed to support interoperable machine-to-machine interaction over a network.
5.	Main Jar file required in controller?
jackson-databind: General data-binding functionality for Jackson: works on core streaming API
jackson-core: Core Jackson processing abstractions (aka Streaming API), implementation for JSON
spring-websocket: support for WebSocket-style messaging in web applications
spring-messaging: support for integrating with messaging systems
javax.websocket-api: Developing RESTful Services with WebSockets
6.	What is difference b/w $rootScope and $scope?
A property assigned with $scope cannot be used outside the controller in which it is defined whereas a property assigned with $rootScope can be used anywhere.
7.	What is $location in angular js?
The $location service parses the URL in the browser address bar (based on the window.location) and makes the URL available to your application. Changes to the URL in the address bar are reflected into $location service and changes to $location are reflected into the browser address bar.
8.	What is $http?
$http is used to generate an HTTP request and returns a promise.
status property of $http is responsible to appear status code. 
A response status code between 200 and 299 is considered a success status and will result in the success callback being called. 
Any response status code outside of that range is considered an error status and will result in the error callback being called.
status codes less than -1 are normalized to zero. -1 usually means the request was aborted
9.	What is $cookieStore?
Provides a key-value (string-object) storage that is backed by session cookies. Objects put or retrieved from this storage are automatically serialized or deserialized by AngularJS's toJson/fromJson.
Requires the ngCookies module to be installed. (Defined in js/angular-cookies.js and js/angular-cookies.min).
10.	What is the angular js controller?
AngularJS controllers control the data of AngularJS applications so that we can use this data to web page.
AngularJS controllers are regular JavaScript Objects.

