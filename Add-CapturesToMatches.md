---
external help file: ModernConveniences-help.xml
Module Name: ModernConveniences
online version:
schema: 2.0.0
---

# Add-CapturesToMatches

## SYNOPSIS
Adds named capture group values as note properties to Select-String MatchInfo objects.

## SYNTAX

```
Add-CapturesToMatches [[-MatchInfo] <MatchInfo>] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
Navigating the .NET Regex Group and Capture collections to find a capture group can be
a hassle in some versions of PowerShell.

To simplifies this process, this script just adds simple properties to the MatchInfo objects.

## EXAMPLES

### EXAMPLE 1
```
.*?\b)\s*(?<Email>\S+@\S+)$' addrbook.txt |Add-CapturesToMatches |select Name,Email,Filename
```

Name            Email                Filename
----            -----                --------
Arthur Dent     adent@example.org    addrbook.txt
Tricia McMillan trillian@example.com addrbook.txt

## PARAMETERS

### -MatchInfo
The MatchInfo output from Select-String to augment with named capture group values.

```yaml
Type: MatchInfo
Parameter Sets: (All)
Aliases: InputObject

Required: False
Position: 1
Default value: None
Accept pipeline input: True (ByValue)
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

### Microsoft.PowerShell.Commands.MatchInfo, output from Select-String that used a pattern
### with named capture groups.
## OUTPUTS

### Microsoft.PowerShell.Commands.MatchInfo with additional note properties for each named
### capture group.
## NOTES

## RELATED LINKS

[Add-Member]()

