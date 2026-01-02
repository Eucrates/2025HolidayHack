<img src="../images/BlobStorageBanner.png"
		alt="Blob Storage Challenge Banner"
		style="display: block; margin: 0 auto"/>
		
<img src="../images/BlobStorage.png"
		alt="Blob Storage Challenge"
		style="display: block; margin: 0 auto"/>

<img src="../images/BlobStorageWelcome.png"
		alt="Blob Storage Welcome"
		style="display: block; margin: 0 auto"/>

To complete the first few steps, we just follow along with the instructions on the screen.

<img src="../images/BlobStorageStep1.png"
		alt="Blob Storage Step 1"
		style="display: block; margin: 0 auto"/>

<img src="../images/BlobStorageHelpLess.png"
		alt="Blob Storage Help Less"
		style="display: block; margin: 0 auto"/>

<img src="../images/BlobStorageAccountLess.png"
		alt="Blob Storage Account Less"
		style="display: block; margin: 0 auto"/>
		
<img src="../images/BlobStorageSuspiciousAccount.png"
		alt="Blob Storage Suspicious Account"
		style="display: block; margin: 0 auto"/>

We're asked to find a suspicious account with a common misconfiguration.  neighborhood2 is using an out-dated TLS mode as it's minimum allowed version.

```
$ az storage account show --name neighborhood2 | less
```

<img src="../images/BlobStorageContainerList.png"
		alt="Blob Storage Container List"
		style="display: block; margin: 0 auto"/>

Next, we need to list the containers in the neighborhood2 account:

```
$ az stoarage containerlist --account-name neighborhood2
```

<img src="../images/BlobStorageBlobList.png"
		alt="Blob Storage List"
		style="display: block; margin: 0 auto"/>
		
Then we look at the blob list in the public container of neigborhood2 with

```
$ az stoarge blob list --account-name neighborhood2 --container-name public
```

<img src="../images/BlobStorageAdminCredentials.png"
		alt="Blob Storage Admin Credentials"
		style="display: block; margin: 0 auto"/>
		
To read the file we can use

```
$ az storage blob download --account-name neighborhood2 --container-name public --name 'admin_credentials.txt' --file /dev/stdout | less
```

<img src="../images/BlobStorageCredentialFile.png"
		alt="Blob Storage Credential File"
		style="display: block; margin: 0 auto"/>
		
<h4 style="text-align: left;"><a href="IntroToNmap.md" style="text-decoration: none; color: red"</a><< Intro to Nmap </h4><h4 style="text-align: right;"><a href="SpareKey.md" style="text-decoration: none; color: green"</a>Spare Key >></h4>