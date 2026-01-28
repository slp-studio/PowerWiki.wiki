# Waring!! 
The PS1 code may contain malware. Do not run it without permission. Even if it's from PowerWiki, don't trust it.

## **Name Semple**

`$name = Read-Host "What is your name"
Write-Host "Nice to meet you $name ."`

## **AssemblyName Semple**

1. Add-Type -AssemblyName System.Windows.Forms
2. Add-Type -AssemblyName Microsoft.VisualBasic

`Add-Type -AssemblyName System.Windows.Forms`
<br>
`Add-Type -AssemblyName Microsoft.VisualBasic`

`$Question = [Microsoft.VisualBasic.Interaction]::InputBox("What is your name","");`
<br>
`$meet = [System.Windows.Forms.MessageBox]::Show("Nice to meet you $Question .")`