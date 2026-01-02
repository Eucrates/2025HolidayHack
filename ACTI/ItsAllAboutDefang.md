<img src="../images/DefangBanner.png" 
        alt="Orientation Banner" 
        style="display: block; margin: 0 auto" />
        
<img src="../images/DefangTerminal.png" 
        alt="Orientation Banner" 
        style="display: block; margin: 0 auto" />
        
In his office at City Hall, Ed asks us to find and block all indicators of compromise (IOCs) from incoming emails.

We're given an email and asked to find sketchy domains, ip addresses, urls and email addresses using [regular expressions](https://en.wikipedia.org/wiki/Regular_expression) (regex), which are formalized patterns find specific matches in text. ([Regex101](https://regex101.com/) is a great website for building and testing regular expressions)  Then, we're to render them harmless using [sed](https://linux.die.net/man/1/sed), a stream editor that can parse and alter text as it's being processed.

Examining the email, we can probably safely ignore the internal dosisneighborhood.corp domain and focus on suspicious external domains.  The following regex searches for all urls that have any combination of letters and numbers followed by a dot, repeated any number of times and ending with .mail. This found three icicleinnovations.mail domains and subdomains.  

<img src="../images/DefangExtraction.png"
		alt="Extraction Terminal"
		style="display: block; magin: 0 auto" />

<b><u>Domains</b></u>:

```
[a-zA-Z0-9-\.]*([a-zA-Z0-9-]+\.mail)
```

<b><u>IP addresses</u></b>: 

```
\b(?!(10\.))(?:(?:2(?:[0-4][0-9]|5[0-5])|[0-1]?[0-9]?[0-9])\.){3}(?:(?:2([0-4][0-9]|5[0-5])|[0-1]?[0-9]?[0-9]))\b
```

<u>\b(?!(10\\.))</u> ignores all ip addresses that start with 10, which appear to be on the local private dosisneighborhood network.

<u>2(?:[0-4][0-9]|5[0-5])</u> matches the digits 2 followed by 0-4 followed by 0-9 or 2 followed by 5 followed by 0-5.  This represents the numbers 200-255.  

<u>|[0-1]?[0-9]?[0-9])\\.</u> allowes the match to be 0-199 instead of 200-255, covering the valid range of IP octets. It then ensures each match is then followed by a period. 

<u>{3}</u> repeats the match three times. 

The final section matches 0-255 without a period at the end, completing the IP address.

<b><u>URLs</u></b>:

```
https?:\/\/(www\.)?[-a-zA-Z0-9@:%._\+~#=]{1,256}\.[a-zA-Z0-9()]{1,6}\b([-a-zA-Z0-9()@:%_\+.~#?&//=]*)
``` 

This matches any http or https followed by ://. The www is an optional match. Next at least one and up to 256 valid url characters followed by a dot, followed by any number of valid url subdomains.  The full specification for valid URLs can be found in [RFC 3986](https://datatracker.ietf.org/doc/html/rfc3986).

<b><u>Email addresses</u></b>:

```
\b[A-Za-z0-9._%+-]+@(?:(?!dosisneighborhood\.corp)[A-Za-z0-9.-]+\.[A-Za-z]{2,})\b
```

This ignores the valid dosisneighborhood.corp email addresses.

Once we've extracted all the IOCs, we need to render them harmless.  We do this with sed.

<img src="../images/DefangSed.png"
		alt="Extraction Terminal"
		style="display: block; magin: 0 auto" />
		
```
s/:\//[://]/g;
``` 
puts square brackets around all :// (the g means replace all instances.  Probably unecessary here because any url should only have one set)

``` 
s/\./[.]/g;
```  
puts square brackets around all periods

```
s/http/hxxp/g;
```
 replaces all instances of http with hxxp

```
s/@/[@]/g
```
  puts square brackets around all @ symobols

<img src="../images/IOCsDefanged.png"
		alt="Defanged IOCs"
		style="display: block; margin: 0 auto" />
		
Upon submission, we find that we have sucessfully defanged all the IOCs

<img src="../images/DefangedReport.png"
		alt="Defanged IOCs"
		style="display: block; margin: 0 auto" />
		
<h4 style="text-align: left;"><a href="HolidayHackOrientation.md" style="text-decoration: none; color: red"</a><< Orientation </h4><h4 style="text-align: right;"><a href="NeighborhoodWatchBypass.md" style="text-decoration: none; color: green"</a>Neighborhood Watch Bypass >></h4>