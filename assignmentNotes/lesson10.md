# Lesson 10: Deployment to the Cloud

No one except you can access your app when you run it on your laptop.  Your laptop does not have a public IP address or DNS name.  You must deploy your app to a machine that has both, and furthermore, as it will be running on the Internet, your app must use HTTPS, so it will need an SSL certificate.

## What an Internet Deployment Needs

1. **Server hardware** (or a cloud service)
2. **Public IP address**
3. **DNS name** (yourapp.onrender.com)
4. **SSL certificate** (HTTPS — provided by Render automatically)
5. **Cloud database** (Neon — cloud Postgres)
6. **Environment variables** (secrets don't go in Git)
7. **Automated deployment** (push to GitHub → Render redeploys)

Cloud providers handle most of this for free at small scale.

For this purpose, we use a cloud provider called Render.com.  Of course, there are others.  We also use Neon.com to provide a cloud resident database.  You will create free accounts for both of these.

Render deployments are slow on the Render free plan. Be patient.  Your app also sleeps after a period of inactivity, and it will wake up slowly.

## Readying your back end app for deployment

First, eliminate possible points of abuse:

- No access by bots.  We use a Captcha.
- No access to unprotected information.  Disable the analytics routes.  (One could implement an administrator role instead, but we won't do that now.) If you have implemented the `GET /api/users/:id` route, disable that too.
- Limit the number of entries any one user can create.  A malign user could fill the database up with junk.
- Verify the email address.  The user would get an email, to which they would have to respond to complete registration.  We won't do that, but a real application would.
- All of the security middleware and protections described in Lesson/Assignment 8 must also be present.

The way the Captcha works is this: The front end has a little control provided by, and loaded from, Google. That control collects mouse and keyboard input, to see if you are acting as randomly as people do.  Then, when the user clicks the checkbox, the accumulated information is sent in to the back end in the body of the request, along with the other registration information.  The back end sends this stuff to a Google service for evaluation, and responds with an error if the input suggests that a bot clicked the box.  You need to set up the Captcha service on your Google account, and you need to add additional code to the register function to do the checking.

## You need a cloud resident database

Your app can connect to a database in a cloud while running locally.  Connection is made outbound, and the database will use a public IP address and DNS name.  However, an app in the cloud can't connect to your local database.  You will set up a neon.com account.  As neon.com provides ordinary Postgres, no code changes to your app are necessary.

## Deploying to Render

You deploy to Render by creating a service and pointing at your Github repository.  Render loads your code from Github.  You also configure your Render service with a build command, a start command, and your environment variables, because the .env file is not in Github.

Render logs results as your app is deployed.  If the deployment fails, look at the log.   (Are there production dependencies that are in your package.json as dev dependencies? Did you set up the environment variables correctly?) 

Render also logs whatever your app writes to the console.  If your deployed app is not working correctly, the log may give insight on the reason for the problem.

Once your deploy has succeeded, Render will display the URL for the service.  You should change your Postman tests to connect to this URL instead of to localhost, and then you should test all your operations with Postman.

## Testing with the front end

The front end is provided for you.  It is similar to the project you built for React, but more basic in appearance.  Conceivably you could plug in your own front end, but we don't want you to do that.  To do so would lead to your spending a lot of time on the front end when you need to be learning Node.

You can run the sample front end to test the functions of your app, configuring it to point first to your local back end, and then to the one deployed on Render.

## Advanced topics: Third Party Cookies and Cross Origin Resource Sharing (CORS)

Suppose you have a front end that you want to deploy to the cloud, and suppose it will communicate with your back end.  The front end might be served up from `https://x.y.z`, and the back end might reside at `https://a.b.c`.  Well, it probably won't work.  When the back end sets the cookie, most browsers will not store it because it is a third party cookie, and these are not allowed by most browsers any more.  So, what to do?

**Method 1:** You set up a proxy.  The browser connects to the proxy, and the proxy connects to the back end.  The proxy appears to the browser as if it were at `https://x.y.z`, that is, the same as the origin of the front end.  When you run the sample front end on your laptop, it is using the Vite proxy for exactly this purpose.  However, you can't deploy the Vite proxy to a cloud provider like Vercel.  Instead, you would use the proxy that Vercel provides.

**Method 2:** You serve up the front end and the back end from the same cloud service.  The Node service you deploy to Render could serve up the front end as well.  For React applications, you do a React build, and deliver the files to the Node public directory.

**Method 3:** You have an enterprise domain, say it's y.z, and you serve up the front end from `https://x.y.z` and the back end from `https://w.y.z`.  Then, the cookie and the front end would reside in the same domain, so it would not be a third party cookie.  This is approach is very common for production applications.  You can't do this with Render.com on the free plan though -- they don't provide a domain for you.

Suppose you use Method 3.  Now you have another problem.  The front end and the back end are on different origins.  An origin is *scheme* plus *host* plus *port*.  For `https://x.y.z:8080` the scheme is https, the host is x.y.z, and the port is 8080.  All must match or the browser identifies the operation as being cross-origin.

Browsers limit cross-origin access.  Usually, the browser sends a pre-flight request to the back end asking if the operation is to be permitted.  The pre-flight request includes the IP address of the front end.  The back end replies which if any operations (GET, PUT, etc.) are permitted for that IP address, whether credentials may be sent, and which headers are allowed.  Depending on the results returned, the browser may or may not send the request.  If it does send the request, it may modify it in certain ways, according to the information provided in the pre-flight response. 

You can configure your app to make specific responses to pre-flight requests using the CORS package from npm.  You do not need to do this for the class, because we are not using Method 3, but production applications likely would.

## Thoughts about Lesson/Assignment 11

Assignment 10 is pretty easy, because exact directions are given.  So, you'll have a little extra time after you finish it, probably.  Have a peek at Lesson/Assignment 11.  The assignment asks you to add one or two enhancements to your app.  You choose the enhancements, but please get some guidance from a mentor on whether your choices can be done in the available time, and whether they show the appropriate Node skills.  You can choose from the ideas we suggest, or you can do something else.