<img src="../images/TheOpenDoorBanner.png"
		alt="The Open Door Banner"
		style="display: block; margin: 0 auto"/>
		
<img src="../images/TheOpenDoor.png"
		alt="The Open Door"
		style="display: block; margin: 0 auto"/>
		
<img src="../images/TheOpenDoorWelcome.png"
		alt="Welcome Screen"
		style="display: block; margin: 0 auto"/>
		
The first few challenges can be solved by following the instructions on the screen:

<img src="../images/TheOpenDoorGroupList.png"
		alt="Group List"
		style="display: block; margin: 0 auto"/>
		
<img src="../images/TheOpenDoorGroupListTableFormat.png"
		alt="Group List Table Format"
		style="display: block; margin: 0 auto"/>
		
<img src="../images/TheOpenDoorNSGs.png"
		alt="Network Security Groups"
		style="display: block; margin: 0 auto"/>
				
<img src="../images/TheOpenDoorInspectWeb.png"
		alt="Inspect Web NSG"
		style="display: block; margin: 0 auto"/>
		
To inspect the web nsg we can enter

```
$ az network nsg show --name nsg-web-eastus --resource-group theneighborhood-rg1 | less
```

<img src="../images/TheOpenDoorInspectMGMT.png"
		alt="Inspect MGMT NSG"
		style="display: block; margin: 0 auto"/>
		
Just change web to mgmt and the resource group to rg2

```
$ az network nsg show --name nsg-mgmt-eastus --resource-group theneighborhood-rg2 | less
```

<img src="../images/TheOpenDoorInspectNSGRules.png"
		alt="Inspect NSG Rules"
		style="display: block; margin: 0 auto"/>
		
We can review the rules for each nsg-name / resource-group

```
$ az network nsg rule list --nsg-name nsg-production-eastus --resource-group theneighborhood-rg1 | less
```

<img src="../images/TheOpenDoorSuspectRule.png"
		alt="Suspicious Rule"
		style="display: block; margin: 0 auto"/>

The rule allowing RDP connections from the open internet looks suspicious. We can examine it more closely:

```
$ az network nsg rule show -g theneighborhood-rg1 --nsg-name nsg-production-eastus -n "Allow-RDP-From-Internet"
```

<img src="../images/TheOpenDoorComplete.png"
		alt="Complete"
		style="display: block; margin: 0 auto"/>
		
<h4 style="text-align: left;"><a href="SpareKey.md" style="text-decoration: none; color: red"</a><< Spare Key</h4><h4 style="text-align: right;"><a href="Owner.md" style="text-decoration: none; color: green"</a>Owner >></h4>

