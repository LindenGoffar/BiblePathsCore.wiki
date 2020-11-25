# Intro
Below you will find a list of actions that can be performed through the BiblePaths set of APIs.
**Note:** I do most of my validation and data insertion tasks using PowerShell and for this reason the samples I've included below for each API are written in PowerShell, you are of course to use whatever tools you like and feel free to update this guide with tips and tricks. 

## Retrieve all supported Bibles and Books
https://www.biblepaths.net/API/Bibles

> `$BaseURI = "https://www.biblepaths.net"`
> `Invoke-RestMethod -Method Get -Uri "$BaseURI/API/Bibles"`

## Retrieve a specific Bible and Books
https://www.biblepaths.net/API/Bibles/KJV-EN

> `$BaseURI = "https://www.biblepaths.net"`
> `Invoke-RestMethod -Method Get -Uri "$BaseURI/API/Bibles"`
> `Invoke-RestMethod -Method Get -Uri "$BaseURI/API/Bibles/KJV-EN"`