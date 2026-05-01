---
external help file: ModernConveniences-help.xml
Module Name: ModernConveniences
online version:
schema: 2.0.0
---

# Invoke-WindowsPowerShell

## SYNOPSIS
Runs commands in Windows PowerShell (typically from PowerShell Core).

## SYNTAX

### CommandBlock
```
Invoke-WindowsPowerShell [-CommandBlock] <ScriptBlock> [[-BlockArgs] <PSObject[]>]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

### CommandText
```
Invoke-WindowsPowerShell [-CommandText] <String> [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
{{ Fill in the Description }}

## EXAMPLES

### EXAMPLE 1
```
Invoke-WindowsPowerShell '$PSVersionTable.PSEdition'
```

Desktop

### EXAMPLE 2
```
Invoke-WindowsPowerShell {Param($n); Get-WmiObject Win32_Process -Filter "Name like '$n'" |foreach ProcessName} power%
```

PowerToys.exe
PowerToys.Awake.exe
PowerToys.FancyZones.exe
PowerToys.KeyboardManagerEngine.exe
PowerLauncher.exe
powershell.exe
powershell.exe

### EXAMPLE 3
```
Invoke-WindowsPowerShell { Get-ADDefaultDomainPasswordPolicy }
```

ComplexityEnabled           : True
DistinguishedName           : DC=fabrikam,DC=com
LockoutDuration             : 00:20:00
LockoutObservationWindow    : 00:20:00
LockoutThreshold            : 3
MaxPasswordAge              : 90.00:00:00
MinPasswordAge              : 2.00:00:00
MinPasswordLength           : 12
objectClass                 : {domainDNS}
objectGuid                  : 1d032086-5e5b-434c-a028-9eba90b663be
PasswordHistoryCount        : 5
ReversibleEncryptionEnabled : False

### EXAMPLE 4
```
Invoke-WindowsPowerShell { Get-ADGroupMembers Taskmaster |Select-Object -ExpandProperty Name }
```

Greg Davies
Alex Horne

### EXAMPLE 5
```
Invoke-WindowsPowerShell { Get-ADPrincipalGroupMembership  alexh |Select-Object -ExpandProperty Name }
```

Taskmaster
The Horne Section

## PARAMETERS

### -CommandBlock
A script block to run.

```yaml
Type: ScriptBlock
Parameter Sets: CommandBlock
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -BlockArgs
Parameters to the script block.

```yaml
Type: PSObject[]
Parameter Sets: CommandBlock
Aliases:

Required: False
Position: 2
Default value: @()
Accept pipeline input: False
Accept wildcard characters: False
```

### -CommandText
The text of the command to run.

```yaml
Type: String
Parameter Sets: CommandText
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ProgressAction
{{ Fill ProgressAction Description }}

```yaml
Type: ActionPreference
Parameter Sets: (All)
Aliases: proga

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES

## RELATED LINKS

[Stop-ThrowError]()

