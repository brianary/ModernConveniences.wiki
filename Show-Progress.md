---
external help file: ModernConveniences-help.xml
Module Name: ModernConveniences
online version: https://docs.microsoft.com/dotnet/standard/base-types/substitutions-in-regular-expressions
schema: 2.0.0
---

# Show-Progress

## SYNOPSIS
Performs an operation against each item in a collection of input objects, with a progress bar.

## SYNTAX

```
Show-Progress [[-Activity] <String>] [[-Status] <ScriptBlock>] [[-Process] <ScriptBlock>]
 -InputObject <PSObject> [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
{{ Fill in the Description }}

## EXAMPLES

### EXAMPLE 1
```
1..10 |Show-Progress -Activity 'Processing' {"$_"} {Write-Host "item: $_"; sleep 2}
```

Provides a progress indicator for a script block.

### EXAMPLE 2
```
1..10 |Show-Progress |foreach {Write-Host "item: $_"; sleep 2}
```

Same as previous example, but adds a progress indicator within an existing pipeline.

## PARAMETERS

### -Activity
The progress title text to display.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: Processing
Accept pipeline input: False
Accept wildcard characters: False
```

### -Status
A script block to generate status text from each $PSItem ($_).

```yaml
Type: ScriptBlock
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: {$_ |ConvertTo-Json -Compress}
Accept pipeline input: False
Accept wildcard characters: False
```

### -Process
A script block to execute for each $PSItem ($_).

```yaml
Type: ScriptBlock
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: {$_}
Accept pipeline input: False
Accept wildcard characters: False
```

### -InputObject
An item to process.

```yaml
Type: PSObject
Parameter Sets: (All)
Aliases:

Required: True
Position: Named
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

### System.Management.Automation.PSObject to process.
## OUTPUTS

## NOTES

## RELATED LINKS
