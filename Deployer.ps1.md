A sample 'deployer.ps1' file

```
$WorkingDirectory = Get-Location
$CurrentDate = Get-Date -Format yyyy-MM-dd.hh-mm-ss
$LogFilePath = "$WorkingDirectory\$CurrentDate.log"

Start-Transcript -Path $LogFilePath

$EnvironmentName = Read-Host "Please enter the environment you would like to deploy to (LOCAL, QA, UAT, LIVE_CMS, LIVE)"

# Figure out which scripts need to be run on the server
$ServerScripts = @();
$ServerScripts += "$PSScriptRoot\Common\sc-items.js"
$ServerScripts += "$PSScriptRoot\Common\sc-templates.js"
$ServerScripts += "$PSScriptRoot\Common\sc-media.js"
$ServerScripts += "$PSScriptRoot\Environments\$EnvironmentName-Server.js"

Get-ChildItem "." -Filter *.js -Name | Foreach-Object { $ServerScripts += "$WorkingDirectory\$_" }

Write-Host "The following script files will be run on the server:" -ForegroundColor Yellow

$ServerScripts

# Build temporary script to contain server running scripts
$ServerScriptsAsJsArray = ""
$ServerScripts | ForEach-Object { $EscapedPath = $_.ToString().Replace("\", "\\"); $ServerScriptsAsJsArray += "'$EscapedPath'," }
$ServerScriptsAsJsArray = $ServerScriptsAsJsArray.TrimEnd(',')

"var scripts = [ $ServerScriptsAsJsArray ];" | Out-File "$PSScriptRoot\temp.js"

# Prepare scripts for local command line tool
$ClientScripts = @();
$ClientScripts += "$PSScriptRoot\Environments\$EnvironmentName-Client.js"
$ClientScripts += "$PSScriptRoot\temp.js"
$ClientScripts += "$PSScriptRoot\Common\push-scripts.js"

Write-Host "=== RUNNING SINJ ===" -ForegroundColor Yellow

# Run SINJ
& "$PSScriptRoot\Common\Sinj.CommandLine.exe" $ClientScripts | Out-Host

Remove-Item "$PSScriptRoot\temp.js"

Stop-Transcript

# Check for errors and display message (without line breaks)
$LogContent = Get-Content $LogFilePath | Out-String
$LogContent = $LogContent -replace "`n", "" -replace "`r", "" -replace " ", ""

if($LogContent.Contains("Sinj.CommandLineCompletedSuccessfully"))
{
    Write-Host "Sinj.CommandLine SUCCESS" -Foreground "Green"
}
else
{
    Write-Host "Sinj.CommandLine FAILURE" -Foreground "Red"
}

if($LogContent.Contains("Sinj.PushHandlerCompletedSuccessfully"))
{
    Write-Host "Sinj.PushHandler SUCCESS" -Foreground "Green"
}
else
{
    Write-Host "Sinj.PushHandler FAILURE" -Foreground "Red"
}
```