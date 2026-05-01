---
external help file: ModernConveniences-help.xml
Module Name: ModernConveniences
online version: https://en.wikipedia.org/wiki/Magic_number_(programming)
schema: 2.0.0
---

# Test-Range

## SYNOPSIS
Returns true from an initial condition until a terminating condition; a latching test.

## SYNTAX

```
Test-Range [[-After] <ScriptBlock>] [[-Before] <ScriptBlock>] -InputObject <Object> [-Filter]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
{{ Fill in the Description }}

## EXAMPLES

### EXAMPLE 1
```
Get-Item *.ps1 |Test-Range {$_.Name -like 'Join-*.ps1'} {$_.Name -like 'New-*.ps1'} -Filter |select Name
```

Name
----
Join-FileName
Join-Keys
Measure-DbColumn
Measure-DbColumnValues
Measure-DbTable
Measure-Indents
Measure-StandardDeviation
Measure-TextFile
Merge-Json
Merge-PSObject
Merge-XmlSelections

## PARAMETERS

### -After
Latch: The initial condition which will begin the matching range.
Inclusive: Includes the input object that this condition evaluates a true value for.

```yaml
Type: ScriptBlock
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: {$true}
Accept pipeline input: False
Accept wildcard characters: False
```

### -Before
Unlatch: The terminating condition for the matching range.
Exclusive: Excludes the input object that this condition evaluates a true value for.

```yaml
Type: ScriptBlock
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: {$false}
Accept pipeline input: False
Accept wildcard characters: False
```

### -InputObject
The input value to test.

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -Filter
Passes through the input values that match the range rather than returning true or false.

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

### Any object to test.
## OUTPUTS

### System.Boolean, or the input object if -Filter is specified.
## NOTES

## RELATED LINKS
