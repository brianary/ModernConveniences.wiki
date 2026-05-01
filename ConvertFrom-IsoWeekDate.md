---
external help file: ModernConveniences-help.xml
Module Name: ModernConveniences
online version: https://en.wikipedia.org/wiki/ISO_week_date
schema: 2.0.0
---

# ConvertFrom-IsoWeekDate

## SYNOPSIS
Returns a DateTime object from an ISO week date string.

## SYNTAX

```
ConvertFrom-IsoWeekDate [[-InputObject] <String>] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
{{ Fill in the Description }}

## EXAMPLES

### EXAMPLE 1
```
ConvertFrom-IsoWeekDate 2000-W01-1
```

Monday, January 3, 2000 00:00:00

### EXAMPLE 2
```
ConvertFrom-IsoWeekDate 2022-W08-2
```

Tuesday, February 22, 2022 00:00:00

## PARAMETERS

### -InputObject
An ISO week date of the formatt ####-W##-#.

```yaml
Type: String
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

### System.String containing an ISO week date.
## OUTPUTS

### System.DateTime corresponding to the ISO week date.
## NOTES

## RELATED LINKS

[https://en.wikipedia.org/wiki/ISO_week_date](https://en.wikipedia.org/wiki/ISO_week_date)

