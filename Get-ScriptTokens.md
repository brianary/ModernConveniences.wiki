---
external help file: ModernConveniences-help.xml
Module Name: ModernConveniences
online version: https://learn.microsoft.com/dotnet/api/system.management.automation.language.token
schema: 2.0.0
---

# Get-ScriptTokens

## SYNOPSIS
Returns the parsed PowerShell tokens from a script file.

## SYNTAX

```
Get-ScriptTokens [-Path] <String> [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
{{ Fill in the Description }}

## EXAMPLES

### EXAMPLE 1
```
Get-ScriptTokens Get-ScriptTokens.ps1 |Format-Table Kind,TokenFlags,Text
```

|      Kind              TokenFlags Text
|      ----              ---------- ----
|   Comment      ParseModeInvariant \<#…
|   NewLine      ParseModeInvariant …
|   NewLine      ParseModeInvariant …
|  LBracket                    None \[
|Identifier TypeName, AttributeName CmdletBinding
...

## PARAMETERS

### -Path
The file to parse.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: True (ByPropertyName)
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

### System.String containing the path to a file to be parsed.
## OUTPUTS

### Management.Automation.Language.Token values parsed from the file.
## NOTES

## RELATED LINKS

[https://learn.microsoft.com/dotnet/api/system.management.automation.language.token](https://learn.microsoft.com/dotnet/api/system.management.automation.language.token)

