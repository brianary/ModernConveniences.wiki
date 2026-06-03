---
external help file: ModernConveniences-help.xml
Module Name: ModernConveniences
online version: https://learn.microsoft.com/dotnet/api/system.collections.generic.hashset-1
schema: 2.0.0
---

# ConvertTo-Hashset

## SYNOPSIS
Reduces a collection to unique items that can be used for mathematical set operations.

## SYNTAX

### FromCollection
```
ConvertTo-Hashset [-FromCollection] <IEnumerable> [-CaseInsensitive] [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

### InputObject
```
ConvertTo-Hashset [-InputObject <Object>] [-CaseInsensitive] [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

## DESCRIPTION
{{ Fill in the Description }}

## EXAMPLES

### EXAMPLE 1
```
ConvertTo-Hashset -FromCollection @(1,2,6,2)
```

1
2
6

### EXAMPLE 2
```
$set = Get-Values |ConvertTo-Hashset
```

Returns a hashset of values from the pipeline.

## PARAMETERS

### -FromCollection
A collection to build a HashSet from.

```yaml
Type: IEnumerable
Parameter Sets: FromCollection
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -InputObject
Values from pipeline to build a HashSet from.

```yaml
Type: Object
Parameter Sets: InputObject
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -CaseInsensitive
Specifies that strings in the set will be compared ignoring case.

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

### Values to add to the HashSet.
## OUTPUTS

### System.Collections.Generic.HashSet`1
## NOTES

## RELATED LINKS

[https://learn.microsoft.com/dotnet/api/system.collections.generic.hashset-1](https://learn.microsoft.com/dotnet/api/system.collections.generic.hashset-1)

