<img src="../images/QuantgnomeLeapBanner.png"
	alt="Quantgnome Leap Banner"
	style="display: block; margin: 0 auto"/>
	
<img src="../images/QuantgnomeLeapWelcome.png"
	alt="Quantgnome Leap Welcome Screen"
	style="display: block; margin: 0 auto"/>

The hints talk about SSH keys, so its likely we have to leap through to a different user with them.  The first key can be found in the hidden .ssh folder in the qgnome user's home directory.

<img src="../images/QuantgnomeLeapKey1.png"
	alt="Key 1 gnome1"
	style="display: block; margin: 0 auto"/>
	
We see in the public key that this pair is the gnome 1 user.  We can ssh into the local box as gnome1 with this private key:

```
qgnome@pqc-server:~$ ssh gnome1@localhost -i id_rsa
```

<img src="../images/QuantgnomeLeapGnome1.png"
	alt="gnome1 user"
	style="display: block; margin: 0 auto;
	"/>
	
Using the same methodology as before, we can ssh into gnome2's account, this time with an ed255129 key

<img src="../images/QuantgnomeLeapGnome2Key.png"
	alt="gnome2 user"
	style="display: block; margin: 0 auto;
	"/>
	
Again, gnome3's key is located in gnome2's .ssh folder. This time it's using the mayo2 algorithm:

<img src="../images/QuantgnomeLeapGnome3Key.png"
	alt="gnome3 user"
	style="display: block; margin: 0 auto;
	"/>

gnome4 uses an ecdsa algorithm:

<img src="../images/QuantgnomeLeapGnome4Key.png"
	alt="gnome4 user"
	style="display: block; margin: 0 auto;
	"/>
	
Finally we can login to the admin's account 

```
gnome4@pqc-server:~$ ssh admin@localhost -i ~/.ssh/id_ecdsa_nistp521_mldsa87
```

<img src="../images/QuantgnomeLeapGnomeFinalLeap.png"
	alt="admin user"
	style="display: block; margin: 0 auto;
	"/>

The flag is in the same folder as the ssh daemon. We can use find for this:

```
$ find / -name *sshd 2>/dev/null
```

<img src="../images/QuantgnomeLeapGnomeSSHD.png"
	alt="SSHD"
	style="display: block; margin: 0 auto;
	"/>

<img src="../images/QuantgnomeLeapGnomeFlag.png"
	alt="Flag"
	style="display: block; margin: 0 auto;
	"/>

<h4 style="text-align: left;"><a href="RogueGnomeIdentityProvider.md" style="text-decoration: none; color: red"</a><< Rogue Gnome Identity Provider</h4><h4 style="text-align: right;"><a href="GoingInReverse.md" style="text-decoration: none; color: green"</a>Going In Reverse >></h4>
