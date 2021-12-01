# Windows Admin Center


## Installing WAC

This is installed on FS01. The first thing I did though was go into MGMt1(DC) and then added the remote management tools to the FS01 machine. This would allow it to modify the services to have WAC work on it. 

Then on FS01 after I logged in I used the `PowerShell` command to go into PowerShell to install WAC.

Then I used the following to retrieve the files and then isntall them on FS01 installation 

`Invoke-WebRequest 'https://aka.ms/WACDownload' -OutFile "$pwd\WAC.msi"`

`$msiArgs = @("/i", "$pwd\WAC.msi", "/qn", "/L*v", "log.txt", "SME_PORT=6516", "SSL_CERTIFICATE_OPTION=generate")`

`Start-Process msiexec.exe -Wait -ArgumentList $msiArgs`

To access the service I navigated from xubuntu-Lan web browser to `https://<ip-of-fs01>:6516`

## Adding ADDS and DNS

To allow AD and DNS access I went into the WAC settings and then Extensions and installed the AD and DNS extensions then connected to the MGMT box with my domain admin account and was able to access the AD and DNS data. 

## Allowing remote PowerShell on MGMT

When I clicked on remote PowerShell it gave me a prompt and allowed me to remotely enable remote PowerShell access from the WAC. 

## Allowing Remote PowerShell and Remote Desktop

The first step that I had in this was to go to the Workstation and allow "Remote Desktop", "Remote Desktop (Websocket)", "Windows Remote Management" and "Windows Remote Management (Compatibility)" through the firewall as well as starting these services and making them start automatically through the services application. After that I was able to log in utilizing these respective sidebar selections and with an adm account login. 

# Implications of WAC

This I believe is just more convenient as it would rely on the browser being secure which in the remote management supply chain so to speak creates another point of failure and for potential security weakness. 