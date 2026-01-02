<img src="../images/SchrodingersScopeBanner.png"
	alt="Schrodinger's Scope Banner"
	style="display: block; margin: 0 auto"/>
	
<img src="../images/SchrodingersScope.png"
	alt="Schrodinger's Scope"
	style="display: block; margin: 0 auto"/>

<img src="../images/SchrodingersScopeInstructions.png"
	alt="Schrodinger's Scope instructions"
	style="display: block; margin: 0 auto;
	width: 85%; height: auto"/>

We're told that antything in the /regiser path is in scope.  However, we still get out of scope errors and after a few visits to sites in that path, our session is terminated.

<img src="../images/SchrodingersScopeTermination.png"
	alt="Schrodinger's Scope Session Terminated"
	style="display: block; margin: 0 auto;
	width: 85%; height: auto"/>

Examining the requests, we see that periodically, a call is made to GnomeU.  This is out of scope.  

<img src="../images/SchrodingersScopeGnomeU.png"
	alt="Schrodinger's Scope GnomeU call"
	style="display: block; margin: 0 auto;"/>

We can supress these calls by using the match and replace feature in Burp Suite to remove calls to GnomeU:

<img src="../images/SchrodingersScopeReplaceGnomeU.png"
	alt="Replace Gnome U"
	style="display: block; margin: 0 auto;"/>
	
Now, when the call is made, the request will effectively be suppressed

<img src="../images/SchrodingersScopeReplacedGnomeU.png"
	alt="Replaced Gnome U"
	style="display: block; margin: 0 auto;"/>

We see the call is made to GnomeU in the original request, but the request being made in item 90 above has removed it.

One of the hints suggest we look for a site map.  We can find it at /register/sitemap.  There, we see a number of interesting endpoints.  Some inscope, some not.  Some of the out of scope endpoints have vulnerabilities that we can discover and then apply inscope.

<img src="../images/SchrodingersScopeSitemap.png"
	alt="Sitemap"
	style="display: block; margin: 0 auto;"/>

Clicking the student login page, we're taken to a registration portal at /register/login. When we try to sign in, we get an invalid forwarding IP error.

 <img src="../images/SchrodingersScopeForwardingIP.png"
	alt="Invalid Forwarding IP"
	style="display: block; margin: 0 auto;"/>

We can solve this with another match and replace to add the X-Forwarded-For header.  I tried 127.0.0.1 and it worked. Now, we get message saying that our credentials are invalid. 

 <img src="../images/SchrodingersScopeXForwardedFor.png"
	alt="X-Forwarded-For"
	style="display: block; margin: 0 auto;"/>

 <img src="../images/SchrodingersScopeInvalid.png"
	alt="Invalid Credentials"
	style="display: block; margin: 0 auto;"/>

Turning to other endpoints on the sitemap, the work in progress (wip) directory appears to have some dev_notes and dev_todos.  The dev_notes gives us a 404, but the dev_todos

 <img src="../images/SchrodingersScopeWIPDev_Todos.png"
	alt="WIP Dev Todos"
	style="display: block; margin: 0 auto;"/>

These credentials don't work, but we can look for a similar endpoint in the register directory.  Indeed, at register/dev/dev_todos we find another list:

 <img src="../images/SchrodingersScopeUpdatedDev_Todos.png"
	alt="Updated Dev Todos"
	style="display: block; margin: 0 auto;"/>
	
and our first inscope vulnerability. These credentials do allow us to login:

<img src="../images/SchrodingersScopeCourses.png"
	alt="Logged in"
	style="display: block; margin: 0 auto;"/>

and we get our second in scope vulnerability.

Looking at the source code we see a commented out link to the course search page.

<img src="../images/SchrodingersScopeSourceCode.png"
	alt="Source Code"
	style="display: block; margin: 0 auto;"/>

We can right click the section and Edit as HTML and remove the comment tags

<img src="../images/SchrodingersScopeEditHTML.png"
	alt="Edit HTML"
	style="display: block; margin: 0 auto;"/>
	
<img src="../images/SchrodingersScopeRemoveComments.png"
	alt="Remove Comments"
	style="display: block; margin: 0 auto;"/>
	
We now have access to the course search and found our third inscope vulnerability:

<img src="../images/SchrodingersScopeCourseSearch.png"
	alt="Course Search"
	style="display: block; margin: 0 auto;"/>

Trying the classic SQL injection technique 

```
' or 1=1;-- 
```

Returns all the courses, and our fourth inscope vulnerability.  

<img src="../images/SchrodingersScopeCourseSearchSQLi.png"
	alt="Course Search SQLi"
	style="display: block; margin: 0 auto;"/>

The results include an unexpected Gnome course which we report immediately for our 5th inscope vulnerability:

<img src="../images/SchrodingersScopeMischief.png"
	alt="Gnome Course"
	style="display: block; margin: 0 auto;
	width: 85%; height: auto"/>

Here, I returned to the sitemap, and checked out the /admin/logs directory.  I got an access violation, but a potentially useful parameter as well.

<img src="../images/SchrodingersScopeAdminLogs.png"
	alt="Admin Logs"
	style="display: block; margin: 0 auto"/>
	
Back in scope, I used the sitemap's /wip/dev/dev_notes endpoint to guess at a similar endpoint in the register root.  We find a note about another work in progress course:

<img src="../images/SchrodingersScopeCourseDeveloperNotes.png"
	alt="Developer Notes"
	style="display: block; margin: 0 auto"/>

We can see in the regular URL for a course, it's listed by course name.

<img src="../images/SchrodingersScopeCourseURL.png"
	alt="Course URL"
	style="display: block; margin: 0 auto"/>

But we get a 404 when trying to access this one.

<img src="../images/SchrodingersScopeCourse404.png"
	alt="Course 404"
	style="display: block; margin: 0 auto"/>

Back to the site map, we see several out of scope wip urls.  Guessing that there might be one located in the register folder, we find register/courses/wip/holiday_behavior.  This time we get a 403 Forbiden message saying our session registration value is invalid.

<img src="../images/SchrodingersScopeCourse403.png"
	alt="Course 403"
	style="display: block; margin: 0 auto"/>

I tried using the password parameter we found at the admin/logs endpoint, but didn't have any luck.  Session sounds like it might be referencing a cookie, and there is a registration cookie set when landing on the login page.  

<img src="../images/SchrodingersScopeRegistrationCookie.png"
	alt="Registration Cookie"
	style="display: block; margin: 0 auto"/>
	
Carefully examining the values that are set by refresing the login page repeatedly, it appears only the last two characters change.  We can brute force these values with Burp Suite to see if we can get a valid registration value and gain access to the holiday_behavior course page.

<img src="../images/SchrodingersScopeSniper.png"
	alt="Burp Suite Intruder Sniper Attack"
	style="display: block; margin: 0 auto;
	width: 85%; height: auto"/>

Setting the last two characters of the registration cookie to be our variable, selecting the brute forcer payload, and using a hex value character set, we have a 256 cookies to try.  We're looking for any other response besides a 403:

<img src="../images/SchrodingersScopeAssessmentComplete.png"
	alt="Assessment Complete"
	style="display: block; margin: 0 auto;
	width: 85%; height: auto"/>

After we receive a 200 code, the remaining attempts redirect us with a 302 to the assessment complete page where we can finalize the test.

 <img src="../images/SchrodingersScopeComplete.png"
	alt="Finalized Assessment"
	style="display: block; margin: 0 auto;
	width: 85%; height: auto"/>



<h4 style="text-align: left;"><a href="SnowCatRCEandPrivEsc.md" style="text-decoration: none; color: red"</a><< Snowcat RCE and Priv Esc</h4><h4 style="text-align: right;"><a href="FindAndShutdownFrostysSnowglobeMachine.md" style="text-decoration: none; color: green"</a>Find and Shutdown Frosty's Snowglobe Machine >></h4>