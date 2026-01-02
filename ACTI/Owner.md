<img src="../images/OwnerBanner.png"
	alt="Owner Banner"
	style="display: block; margin: 0 auto"/>
	
<img src="../images/Owner.png"
	alt="Owner"
	style="display: block; margin: 0 auto"/>
	
<img src="../images/OwnerWelcome.png"
	alt="Owner Welcome Screen"
	style="display: block; margin: 0 auto"/>
	
The first few challenges can be completed by following the onscreen instructions.

<img src="../images/OwnerQuery.png"
	alt="Query"
	style="display: block; margin: 0 auto"/>

<img src="../images/OwnerAdvancedQuery.png"
	alt="Advanced Query"
	style="display: block; margin: 0 auto"/>
	
<img src="../images/OwnerSubscription.png"
	alt="Subscription"
	style="display: block; margin: 0 auto"/>

Here we enter the first subscription ID as instructed

```
$ az role assignment list --scope "/subscriptions/2b0942f3-9bca-484b-a508-abdae2db5e64" --query [?roleDefinition=='Owner']
```

<img src="../images/OwnerPIM.png"
	alt="PIM"
	style="display: block; margin: 0 auto"/>
	
We can find the answer to the question with subscription 065cc24a-077e-40b9-b666-2f4dd9f3a617.

```
$ az role assignment list --scope "/subscriptions/065cc24a-077e-40b9-b666-2f4dd9f3a617" --query [?roleDefinition=='Owner']
```

<img src="../images/OwnerNested.png"
	alt="Nested Group"
	style="display: block; margin: 0 auto"/>
	
To access the nested group we can run

```
$ az ad group member list --group 631ebd3f-39f9-4492-a780-aef2aec8c94e | less
```

<img src="../images/OwnerComplete.png"
	alt="Complete"
	style="display: block; margin: 0 auto"/>

<h4 style="text-align: left;"><a href="TheOpenDoor.md" style="text-decoration: none; color: red"</a><< The Open Door</h4><h4 style="text-align: right;"><a href="../ACTII/RetroRecovery.md" style="text-decoration: none; color: green"</a>Retro Recovery >></h4>