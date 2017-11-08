$date = get-date -format g
$dir = "C:\temp\$date"  
New-Item -type Directory -path $dir


new-item -type directory $(get-date -f MM-dd-yyyy_HH_mm_ss)
mkdir (Get-Date -Format g).Replace("/","-").Replace(":",".")





$pcname = Read-Host "Enter PC Name"

do {
    Write-Host "Creating Error Log of Remote PC ......."
    [System.Threading.Thread]::CurrentThread.CurrentCulture = New-Object "System.Globalization.CultureInfo" "en-US"
    $date = get-date
    $range = $date.adddays(-7)
    $pcname = Read-Host -Prompt "Please Enter PC name"

    Get-WinEvent -ComputerName $pcname -FilterHashtable @{LogName="system","application"; Level=1,2; starttime=$range} | 
    Select-Object @{label="PC"; expression={"$pcname"}},LogName,levelDisplayName,ProviderName,ID,TimeCreated,message | 
    Sort-Object logname | 
    Format-Table -AutoSize | 
    Out-File C:\Eventlog.txt -width 214748

    C:\Eventlog.txt
    $pcname = Read-Host "Enter PC Name" 

} while($pcname -match '.+')




# Parse HTML formatted hyperlinks

Clear-Host

$StartTime = Get-Date -Format "d-MM-yyyy HH:mm:ss"

Write-Host "Script started" $StartTime

Try {

    $urls = Get-Content .\SourceFiles\rawData.txt
    Write-Host "File loaded successfuly. Parsing links..." -ForegroundColor Yellow

    Try {

        $result = @()

        foreach($url in $urls) {
            $array = $url.Split(">").Split("<")
            $result += $array[2]
        }

        $result | Out-File -FilePath .\OutputFiles\parsedUrls.txt -Encoding ascii

        Write-Host "Urls parsed successfuly. Opening file..." -ForegroundColor Green

        Invoke-Item .\OutputFiles\parsedUrls.txt

    }
    Catch {

        Write-Host "Error in parsing URLs" -ForegroundColor Red

    }
}
Catch {

    Write-Host "Error loading file." -ForegroundColor Red

}

$EndTime = Get-Date -Format "d-MM-yyyy HH:mm:ss"
Write-Host "Script ended" $EndTime




$Path = Get-ChildItem -Path C:\Windows\CCMCache -Recurse -Filter Something.MSI
ForEach ( $Installer in ( Get-ChildItem -Path $Path.DirectoryName -Filter *.MSI ) ) {
    Start-Process -Wait -FilePath C:\windows\system32\msiexec.exe -ArgumentList "/i $Installer.FullName transforms=( $( $Installer ).Path )\SoftwareConfig.mst"
    }





how to find all .bat files and execute them one by one?

Try this:

Get-Childitem -Path c:\scripts\run -Filter *.bat | % {& $_.FullName}


You can use

& $file.FullName
within your loop.

I would probably just use a pipeline, though, instead of an explicit foreach loop:

Get-ChildItem C:\scripts\run -Filter *.bat | ForEach-Object { & $_.FullName }
If you want additional checks after each batch file ran:

gci C:\scripts\run -fi *.bat | % {
  & $_.FullName
  if (Test-Path C:\scripts\run\blah.log) {
    ...
  }
}



To run multiple scripts sequentially you can use the -Wait parameter on Start-Process like so:

$scriptsList = 
@(
    'C:\Users\WP\Desktop\Scripts\1.ps1'
    'C:\Users\WP\Desktop\Scripts\2.ps1'
    'C:\Users\WP\Desktop\Scripts\3.ps1'
)

foreach($script in $scriptsList)
{
    Start-Process -FilePath "$PSHOME\powershell.exe" -ArgumentList "-command '& $script'" -Wait
}





PowerShell ForEach $file in $Files




https://stackoverflow.com/questions/29440314/powershell-foreach-file-in-files


Windows PowerShell Loops

http://www.computerperformance.co.uk/powershell/powershell_loops.htm


PowerShell Loops Featuring Do.. While... Until
http://www.computerperformance.co.uk/powershell/powershell_loops_do_while.htm


Use PowerShell Invoke-Command to run scripts on remote computers
https://4sysops.com/archives/use-powershell-invoke-command-to-run-scripts-on-remote-computers/

How to use invoke-command in powershell, to run a script on remote machine
https://stackoverflow.com/questions/42252142/how-to-use-invoke-command-in-powershell-to-run-a-script-on-remote-machine

PowerShell and external commands done right
http://edgylogic.com/blog/powershell-and-external-commands-done-right/







Provide A Batch File To Run Your PowerShell Script From;


http://blog.danskingdom.com/allow-others-to-run-your-powershell-scripts-from-a-batch-file-they-will-love-you-for-it/




