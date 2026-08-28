---
external help file: ModernConveniences-help.xml
Module Name: ModernConveniences
online version: https://webcoder.info/markdown-headers.html
schema: 2.0.0
---

# Select-Each

## SYNOPSIS
Returns each element from a collection for the next process in the pipeline, individually.

## SYNTAX

```
Select-Each [[-InputObject] <PSObject>] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
{{ Fill in the Description }}

## EXAMPLES

### EXAMPLE 1
```
@{A=1;B=2;C=3} |Select-Each |Measure-Object |Select-Object -ExpandProperty Count
```

3

## PARAMETERS

### -InputObject
The collection to return each item from.

```yaml
Type: PSObject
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

### Any collection type.
## OUTPUTS

### Each item contained in the collection.
## NOTES

## RELATED LINKS
