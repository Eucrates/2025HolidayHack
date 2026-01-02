<img src="../images/GoingInReverseBanner.png"
	alt="Going in Reverse Banner"
	style="display: block; margin: 0 auto"/>
	
<img src="../images/GoingInReverse.png"
	alt="Going In Reverse"
	style="display: block; margin: 0 auto"/>
	
Kevin gives us a Commodore 64 BASIC program to examine.

```
10 REM *** COMMODORE 64 SECURITY SYSTEM ***
20 ENC_PASS$ = "D13URKBT"
30 ENC_FLAG$ = "DSA|auhts*wkfi=dhjwubtthut+dhhkfis+hnkz" ' old "DSA|qnisf`bX_huXariz"
40 INPUT "ENTER PASSWORD: "; PASS$
50 IF LEN(PASS$) <> LEN(ENC_PASS$) THEN GOTO 90
60 FOR I = 1 TO LEN(PASS$)
70 IF CHR$(ASC(MID$(PASS$,I,1)) XOR 7) <> MID$(ENC_PASS$,I,1) THEN GOTO 90
80 NEXT I
85 FLAG$ = "" : FOR I = 1 TO LEN(ENC_FLAG$) : FLAG$ = FLAG$ + CHR$(ASC(MID$(ENC_FLAG$,I,1)) XOR 7) : NEXT I : PRINT FLAG$
90 PRINT "ACCESS DENIED"
100 END
```
Line 10 begins with REM, which means it's a comment. Line 20 sets an encrypted password.  LIine 30 sets an encrypted flag: 
```
DSA|auhts*wkfi=dhjwubtthut+dhhkfis+hnkz
```
The apostrophe also comments out the rest of the line, so we don't need the old flag.  Next, it requests a password from the use ron line 40.  On line 50 the program checks that the lengtth of the password entered is the same as the length of the encrypted password, else it prints ACCESS DENIED and exits.  Lie 60 sets up a for loop to run for the length of the password, and line 70 checks that the password entered, when XOR'd with 7 is the same as the encrypted flag.  Using a tool like [CyberChef](https://gchq.github.io/CyberChef/) we can reverse the procedure by XORing each character in the encrypted password with 7 to get the plaintexxt password CS64RULES.  If the encrypted password doesn't match, the program jumps to line 90. If it matches, the program decrypts and prints the flag using the same XOR key.  Again, turning to CyberChef, we can XOR the encrypted flag with 7 and obtain the plaintext: 

```
CTF{frost-plan:compressors,coolant,oil}
```

<h4 style="text-align: left;"><a href="QuantgnomeLeap.md" style="text-decoration: none; color: red"</a><< Quantgnome Leap</h4><h4 style="text-align: right;"><a href="../ACTIII/GnomeTea.md" style="text-decoration: none; color: green"</a>Gnome Tea >></h4>