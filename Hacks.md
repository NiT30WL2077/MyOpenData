Cyberpunk 2077

Archives auslesen

1) Detailliert
Get-ChildItem -Path "C:\Games\PunkCity\mods" -Recurse -Filter *.archive |
>>   Sort-Object Name |
>>   Select-Object Name, @{N='Mod';E={$_.FullName -replace '.*\\mods\\','' -replace '\\archive\\.*',''}}, FullName |
>>   Export-Csv -Path "C:\Games\PunkCity\archive_liste.txt" -Encoding UTF8 -Delimiter "`t"

2) Archivnamen (Powershell)
Get-ChildItem -Path "C:\Games\PunkCity\mods" -Recurse -Filter *.archive |
>>   Sort-Object Name |
>>   ForEach-Object { $_.Name } |
>>   Out-File "C:\Games\PunkCity\archive_liste_names.txt" -Encoding UTF8
