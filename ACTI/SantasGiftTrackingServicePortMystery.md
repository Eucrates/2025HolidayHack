<img src="../images/SantasGiftTrackerBanner.png"
		alt="Santa's Gift Tracking Service Banner"
		style="display: block; margin: 0 auto"/>
		
<img src="../images/SantasGiftTracker.png"
		alt="Santa's Gift Tracking Service"
		style="display: block; margin: 0 auto"/>
		
<img src="../images/SantasGiftTrackerInstructions.png"
		alt="Santa's Gift Tracking Service Instructions"
		style="display: block; margin: 0 auto"/>
		
First, we need to figure out what port the Santa-Tracking Service is listening on. We can do this by following the hint given.  Then to connect, we just use the curl command:

```
$ ss -tlnp
$ curl localhost:12321
```

<img src="../images/SantasGiftTrackerComplete.png"
		alt="Santas Gift Tracking Service Completed"
		style="display: block; margin: 0 auto"/>

<h4 style="text-align: left;"><a href="NeighborhoodWatchBypass.md" style="text-decoration: none; color: red"</a><< Neighborhood Watch Bypass</h4><h4 style="text-align: right;"><a href="VisualNetworkingThinger.md" style="text-decoration: none; color: green"</a>Visual Networking Thinger >></h4>