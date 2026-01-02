<img src="../images/SpareKeyBanner.png"
		alt="Spare Key Banner"
		style="display: block; margin: 0 auto"/>

<img src="../images/SpareKey.png"
		alt="Spare Key"
		style="display: block; margin: 0 auto"/>

<img src="../images/SpareKeyWelcome.png"
		alt="Welcome"
		style="display: block; margin: 0 auto"/>

For the first few challenges, we just follow along with the instructions in the terminal.

<img src="../images/SpareKeyListGroups.png"
		alt="List Resource Groups"
		style="display: block; margin: 0 auto"/>

<img src="../images/SpareKeyListStorageAccounts.png"
		alt="List Storage Accounts"
		style="display: block; margin: 0 auto"/>

<img src="../images/SpareKeyListWebsite.png"
		alt="List Website"
		style="display: block; margin: 0 auto"/>


<img src="../images/SpareKeyContainers.png"
		alt="Storage Containers"
		style="display: block; margin: 0 auto"/>

To find the containers we use

```
$ az storage container list --account-name neighborhoodhoa --auth-mode login
```

<img src="../images/SpareKeyWebsiteFiles.png"
		alt="Find Website Files"
		style="display: block; margin: 0 auto"/>

We can get a list of all stored blobs in the $web container with

```
$ az storage blob list --account-name neighborhoodhoa --auth-mode login --container-name '$web'
```

<img src="../images/SpareKeyLeakedSecrets.png"
		alt="LEAKED_SECRETS File"
		style="display: block; margin: 0 auto"/>
		
To examine the file we use

```
$ az storage blob download --account-name neighborhoodhoa --auth-mode login --container-name '$web' --name 'iac/terraform.tfvars' --file /dev/stdout | less
```

<img src="../images/SpareKeySASToken.png"
		alt="SAS TOken"
		style="display: block; margin: 0 auto"/>

<h4 style="text-align: left;"><a href="BlobStorageChallengeInTheNeighborhood.md" style="text-decoration: none; color: red"</a><< Blob Storage Challenge in the Neighborhood</h4><h4 style="text-align: right;"><a href="TheOpenDoor.md" style="text-decoration: none; color: green"</a>The Open Door >></h4>