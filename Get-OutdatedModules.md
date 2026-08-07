---
external help file: ModernConveniences-help.xml
Module Name: ModernConveniences
online version:
schema: 2.0.0
---

# Get-OutdatedModules

## SYNOPSIS
Returns a list of modules that have upgrades available.

## SYNTAX

```
Get-OutdatedModules [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
{{ Fill in the Description }}

## EXAMPLES

### EXAMPLE 1
```
Get-OutdatedModules
```

Name       Scope       Source    CurrentVersion AvailableVersion Repository
----       -----       ------    -------------- ---------------- ----------
Pester     CurrentUser PSGallery 6.0.0          6.0.1            PSGallery
SelectHtml CurrentUser PSGallery 1.0.15         1.1.16           PSGallery

## PARAMETERS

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

[Get-ModuleScope]()

