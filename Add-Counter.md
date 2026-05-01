---
external help file: ModernConveniences-help.xml
Module Name: ModernConveniences
online version:
schema: 2.0.0
---

# Add-Counter

## SYNOPSIS
Adds an incrementing integer property to each pipeline object.

## SYNTAX

```
Add-Counter [[-PropertyName] <String>] [[-InitialValue] <Int32>] -InputObject <PSObject> [-Force]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
If you want to add a quick index property to objects in a pipeline, this does that.

## EXAMPLES

### EXAMPLE 1
```
Get-PSProvider |Add-Counter Position |select Name,Position
```

Name        Position
----        --------
Registry           1
Alias              2
Environment        3
FileSystem         4
Function           5
Variable           6
Certificate        7

## PARAMETERS

### -PropertyName
The name of the property to add.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: Counter
Accept pipeline input: False
Accept wildcard characters: False
```

### -InitialValue
The starting number to count from.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: 1
Accept pipeline input: False
Accept wildcard characters: False
```

### -InputObject
The object to add the property to.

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

### -Force
Overwrites a property if one with the same name already exists.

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

### System.Management.Automation.PSObject item to add an index property to.
## OUTPUTS

### System.Management.Automation.PSObject with the added index property.
## NOTES

## RELATED LINKS

[Add-Member]()

