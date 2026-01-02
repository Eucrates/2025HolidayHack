<img src="../images/VisualNetworkBanner.png"
		alt="Visual Network Thinger Banner"
		style="display: block; margin: 0 auto"/>

<img src="../images/VisualNetwork.png"
		alt="Visual Network Thinger"
		style="display: block; margin: 0 auto"/>

We're asked to find the IP address of visual-networking.holidayhackchallenge.com using a DNS request.  DNS runs on port 53 by default.  We're given the domain name, and we want to request an A record, which means address.  For detailed information about the DNS protocol, refer to [RFC 1035](https://datatracker.ietf.org/doc/html/rfc1035)

<img src="../images/VisualNetworkDNS.png"
		alt="Visual Network Thinger DNS"
		style="display: block; margin: 0 auto"/>
		
Next we need to demonstrate the TCP three-way handshake that is used to establish a TCP session.  First the client sends a SYN packet, the server responds with a SYN-ACK, and finally the client responds back with an ACK. The most up to date TCP protocol is defined in [RFC 9293](https://www.rfc-editor.org/rfc/rfc9293.html)

<img src="../images/VisualNetworkTCP.png"
		alt="Visual Network Thinger TCP"
		style="display: block; margin: 0 auto"/>
		
Now we're asked to send an HTTP GET request. Hypertext Transfer Protocol is the standard to exchange web content between a client and server. We select GET as the verb per the instructions, any HTTP version will do, and our Host is given. The user agent can be anything we want it to be; the user agent tells the server what type of program is being used to request the HTTP content; depending on the User Agent, the server may send different content (for example, to a mobile device vs a desktop computer.)  The HTTP protocol is defined in [RFC 2616](https://datatracker.ietf.org/doc/html/rfc2616)

<img src="../images/VisualNetworkHTTP.png"
		alt="Visual Network Thinger HTTP GET request"
		style="display: blcok; margin: 0 auto"/>
		
Transport Layer Security is the means by which internet peers can exchange information securely. For example, HTTPS vs plain HTTP traffic. To establish a TLS connection, the client sends a Hello packet, the server sends a Hello back, and then sends its Certificate to verify its identity.  The client sends the types of keys it can accept, then the server sends the cipher to be used based on that. Finally, the server sends a message indicating the handshake is finished.  The TLS protocol is defined in [RFC 8446](https://datatracker.ietf.org/doc/html/rfc8446)

<img src="../images/VisualNetworkTLS.png"
		alt="Visual Network Thinger TLS"
		style="display: block; margin: 0 auto"/>
		
HTTPS requests are essentially identical to HTTP requests, excecpt TLS is used to secure the communications.  HTTPS is explained in [RFC 2818](https://datatracker.ietf.org/doc/html/rfc2818). 

<img src="../images/VisualNetworkHTTPS.png"
		alt="Visual Network Thinger HTTPS"
		style="display: block; margin: 0 auto"/>
		
<h4 style="text-align: left;"><a href="SantasGiftTrackingServicePortMystery.md" style="text-decoration: none; color: red"</a><< Santa's Gift Tracking Service Port Mystery </h4><h4 style="text-align: right;"><a href="VisualFirewallThinger.md" style="text-decoration: none; color: green"</a>Visual Firewall Thinger >></h4>