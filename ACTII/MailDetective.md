<img src="../images/MailDetectiveBanner.png"
		alt="Mail Detective Banner"
		style="display: block; margin: 0 auto"/>
		
<img src="../images/MailDetective.png"
		alt="Mail Detective"
		style="display: block; margin: 0 auto"/>
		
For this challenge, we use curl to access an IMAP mailbox.

<img src="../images/MailDetectiveInstructions.png"
	alt="Instructions"
	style="display: block; margin: 0 auto"/>

We can get a list of mailboxes by supplying the credentials and accessing the correct port:

```
$ curl  imap://dosismail:holidaymagic@localhost:143
```

<img src="../images/MailDetectiveMailboxes.png"
	alt="Mailboxes"
	style="display: block; margin: 0 auto"/>
	
We can check how many messages are in a mailbox with

```
$ curl imap://dosismail:holidaymagic@localhost:143 -X 'STATUS "INBOX" (messages)
```

<img src="../images/MailDetectiveStatus.png"
	alt="Inbox Status"
	style="display: block; margin: 0 auto"/>
	
We can also search a mailbox for specific text, and get two hits for pastebin in the Spam mailbox.

```
$ curl 'imap://dosismail:holidaymagic@localhost:143/Spam?TEXT%20"pastebin"'
```

<img src="../images/MailDetectiveTextSearch.png"
	alt="Text Search"
	style="display: block; margin: 0 auto"/>
	
We can then identify how many messages are in the Spam mailbox:

<img src="../images/MailDetectiveSpam.png"
	alt="Spam Mailbox"
	style="display: block; margin: 0 auto"/>
	
And read individual messages, grepping for 'pastebin':

```
$ curl -u dosismail:holidaymagic "imap://localhost:143/Spam;UID=2" | grep pastebin
```

<img src="../images/MailDetectiveURL.png"
	alt="Pastebin URL"
	style="display: block; margin: 0 auto"/>

<h4 style="text-align: left;"><a href="RetroRecovery.md" style="text-decoration: none; color: red"</a><< Retro Recovery</h4><h4 style="text-align: right;"><a href="IDORableBistro.md" style="text-decoration: none; color: green"</a>IDORable Bistro >></h4>

