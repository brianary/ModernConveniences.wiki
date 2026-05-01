---
external help file: ModernConveniences-help.xml
Module Name: ModernConveniences
online version: https://github.com/PowerShell/PowerShell/issues/26832#issuecomment-4104212817
schema: 2.0.0
---

# Set-Clip

## SYNOPSIS
Sets the contents of the clipboard with formatted HTML support (cross-platform, and more reliably on Linux Wayland).

## SYNTAX

```
Set-Clip [-Append] [-AsHtml] [-PassThru] [[-Value] <String[]>] [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

## DESCRIPTION
{{ Fill in the Description }}

## EXAMPLES

### EXAMPLE 1
```
Get-Content README.md |Set-Clip -PassThru
```

(copies file contents and returns the value copied)

### EXAMPLE 2
```
Get-Content index.html |Set-Clip -AsHtml
```

(copies file contents as HTML for pasting formatted into a document or email)

## PARAMETERS

### -Append
Indicates that the cmdlet should add to the clipboard instead of replacing it.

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

### -AsHtml
Indicates that the cmdlet renders the content as formatted HTML to the clipboard.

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

### -PassThru
Returns an object representing the item with which you're working.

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

### -Value
Specifies, as a string array, the content to copy to the clipboard.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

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

### System.String to store to the system clipboard.
## OUTPUTS

### System.String data from the system clipboard.
## NOTES

## RELATED LINKS

[https://github.com/PowerShell/PowerShell/issues/26832#issuecomment-4104212817](https://github.com/PowerShell/PowerShell/issues/26832#issuecomment-4104212817)

[Invoke-WindowsPowerShell]()

[Get-Clip]()

[Set-Clipboard]()

