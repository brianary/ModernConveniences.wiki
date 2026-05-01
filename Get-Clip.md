---
external help file: ModernConveniences-help.xml
Module Name: ModernConveniences
online version: https://github.com/PowerShell/PowerShell/issues/26832#issuecomment-4104212817
schema: 2.0.0
---

# Get-Clip

## SYNOPSIS
Gets the contents of the clipboard (cross-platform, and more reliably on Linux Wayland).

## SYNTAX

```
Get-Clip [-AsHtml] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
{{ Fill in the Description }}

## EXAMPLES

### EXAMPLE 1
```
Get-Clip
```

(returns clipboard contents)

## PARAMETERS

### -AsHtml
Specifies HTML clipboard data should be returned.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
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

### System.String data from the system clipboard.
## NOTES

## RELATED LINKS

[https://github.com/PowerShell/PowerShell/issues/26832#issuecomment-4104212817](https://github.com/PowerShell/PowerShell/issues/26832#issuecomment-4104212817)

[Get-Clipboard]()

