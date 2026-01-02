<img src="../images/RogueGnomeIdentityProviderBanner.png"
	alt="Rogue Gnome Identity Provider Banner"
	style="display: block; margin: 0 auto"/>
	
<img src="../images/RogueGnomeIdentityProvider.png"
	alt="Rogue Gnome Identity Provider"
	style="display: block; margin: 0 auto"/>
	
Paul gives us a starting point and credentials to begin our pentest:

```
gnome-48371.atnascorp
gnome:SittingOnAShelf
```

He also gives us some starting notes:  
```
# Sites

## Captured Gnome:
curl http://gnome-48371.atnascorp/

## ATNAS Identity Provider (IdP):
curl http://idp.atnascorp/

## My CyberChef website:
curl http://paulweb.neighborhood/
### My CyberChef site html files:
~/www/


# Credentials

## Gnome credentials (found on a post-it):
Gnome:SittingOnAShelf


# Curl Commands Used in Analysis of Gnome:

## Gnome Diagnostic Interface authentication required page:
curl http://gnome-48371.atnascorp

## Request IDP Login Page
curl http://idp.atnascorp/?return_uri=http%3A%2F%2Fgnome-48371.atnascorp%2Fauth

## Authenticate to IDP
curl -X POST --data-binary $'username=gnome&password=SittingOnAShelf&return_uri=http%3A%2F%2Fgnome-48371.atnascorp%2Fauth' http://idp.atnascorp/login

## Pass Auth Token to Gnome
curl -v http://gnome-48371.atnascorp/auth?token=<insert-JWT>

## Access Gnome Diagnostic Interface
curl -H 'Cookie: session=<insert-session>' http://gnome-48371.atnascorp/diagnostic-interface

## Analyze the JWT
jwt_tool.py <insert-JWT>
```

We'll need to login to the identity provider with our credentials to retreive an authorization token, pass the token to the Gnome site to retrieve a session cookie and finally access the diagnostic interface to see what firmware image is being downloaded.

We're also given a jwt_tool to help manipulate json web tokens.

We can get our token by POSTing our credentials to the login page.

<img src="../images/RogueGnomeIdentityProviderToken.png"
	alt="Rogue Gnome Identity Provider"
	style="display: block; margin: 0 auto;
	width: 80%; height: auto"/>
	
We can decode the token with a site like [jwt.io](https://jwt.io).

<img src="../images/RogueGnomeIdentityProviderJWTio.png"
	alt="jwt.io"
	style="display: block; margin: 0 auto;
	width: 80%; height: auto"/>
	
Here in the header we see the algorithm used to encrypt the key, the JSON Web Key Set URL (jku) used to get a public key to verify the signature of the token, and the key id (kid) used in the encryption process.

The payload shows the identity is for the gnome, initial timestap and expiration time, the issuing authority for the token, and that we are not admin.

Lets see what happens when we take the next steps to get a session cookie and try to interact with the diagnostic interface.

After authenticating to the login page and retreiving our token, we send it to atnascorp to get our session cookie.

<img src="../images/RogueGnomeIdentityProviderInitialSessionCookie.png"
		alt="Initial session cookie"
		style="display: block; margin: 0 auto"/>

<img src="../images/RogueGnomeIdentityProviderInitialSession.png"
		alt="Decoded session"
		style="display: block; margin: 0 auto"/>

We see that our admin privileges are still false and that our username is still gnome.  Trying to login to the diagnostic interface with this session gives us an expected failure:

<img src="../images/RogueGnomeIdentityProviderInitialFailedAuth.png"
		alt="Failed Authentication"
		style="display: block; margin: 0 auto;
		width: 85%; height: auto"/>



Our goal is to forge a token to get a session as an admin in order to access the diagnostic interface. If we can set up a rogue jku that we control with a public/private key pair used to sign our own web token, when the interface checks our token, it will use our public key to validate the signature made with our private key.  We just need a place to host our public key.  Luckily, the hints tell us there's a web server running at ```http://paulweb.neighborhood``` and the files are stored in ~/www.

Let's see what the interface is pulling down for the well-known jwks.json  JWKS stands for Json Web Key Set.  

<img src="../images/RogueGnomeIdentityProviderWellKnownJWKS.png"
		alt="Well Known JWKS"
		style="display: block; margin: 0 auto"/>
		
We can create a key pair with a site like [mkjwk.org](https:?/mkjwk.org)

<img src="../images/RogueGnomeIdentityProviderMKJWK.png"
		alt="mkjwk.org"
		style="display: block; margin: 0 auto;
		width: 85%; height: auto"/>

Next we copy the public key and paste it into a file hosted at ~/www.

<img src="../images/RogueGnomeIdentityProviderRogueJWKS.png"
		alt="Rogue JWKS"
		style="display: block; margin: 0 auto"/>

We can now use the [jwt_tool.py](https://github.com/ticarpi/jwt_tool) provided to alter our web token. To create a signature, the tool needs the private key to be in PEM format. We can use [8gwifi.org](https://8gwifi.org/jwkconvertfunctions.jsp) for this.  Copy the Public and Private Keypair from mkjwk.org and paste it into the JWK to PEM converter on 8gwifi.org.

<img src="../images/RogueGnomeIdentityProviderRoguePEM.png"
		alt="mkjwk.org"
		style="display: block; margin: 0 auto;
		width: 85%; height: auto"/>
		
Then copy the PEM Private Key to our machine.

<img src="../images/RogueGnomeIdentityProviderRoguePEMCopied.png"
		alt="mkjwk.org"
		style="display: block; margin: 0 auto"/>

Loading our token into the jwt_tool with the -T flag for tamper, -S flag to denote the algorithm, and -pr for the private key, we can easily change values in the header and body of the token then sign it. We update the jku to point it to our rogue jwks file.

<img src="../images/RogueGnomeIdentityProviderJWT_TOOL1.png"
		alt="jwt_tool.py"
		style="display: block; margin: 0 auto"/>

Then we update the body to set admin to True.
		
<img src="../images/RogueGnomeIdentityProviderJWT_TOOL2.png"
		alt="jwt_tool.py"
		style="display: block; margin: 0 auto"/>

With our new signed token we can request a session.

```
$ curl -v http://gnome-48371.atnascorp/auth?token=<TOKEN>
```

<img src="../images/RogueGnomeIdentityProviderRequestSession.png"
		alt="Reqest Session"
		style="display: block; margin: 0 auto;
		width: 85%; height: auto"/>
		
Finally, we can access the diagnotsitc interface and see the firmaware version

```
curl -H 'Cookie: session=<session cookie>' http://gnome-48371.atnascorp/diagnostic-interface
```

<img src="../images/RogueGnomeIdentityProviderAccessInterface.png"
		alt="Reqest Session"
		style="display: block; margin: 0 auto;
		width: 85%; height: auto"/>
		
<h4 style="text-align: left;"><a href="DosisNetworkDown.md" style="text-decoration: none; color: red"</a><< Dosis Network Down </h4><h4 style="text-align: right;"><a href="QuantgnomeLeap.md" style="text-decoration: none; color: green"</a>Quantgnome Leap >></h4>