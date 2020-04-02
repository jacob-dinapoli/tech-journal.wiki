The easiest way to start powershell is to launch it from the start menu.  You can also type powershell at the command prompt.  The following shows starting powershell as a limited user and also from the command prompt.  Try both.  We will be using an unprivileged account on workstation 1 unless otherwise specified. 

- Step One: Path, shortcuts, command completion and history
     - Execute the following commands:
          - Write-Host $env:Path
          - cd c:\Users
          - pwd
          - cd ~
          - pwd
          - history
- Step Two: Looping
     - The following code sequence shows assignment of the $env:Path string to the $mypath variable, followed by the conversion of that path to an array using the split operator.  Once we have the array, we loop through it using the Foreach method.  Give this a try.
          - $mypath = $env:Path
          - Write-Host $mypath
               - foreach($item in $mypath.split(';'))
               - {
               - Write-Host $item
               - }
- Step Three: Aliasing and Get-ChildItem
