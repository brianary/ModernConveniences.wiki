---
external help file: ModernConveniences-help.xml
Module Name: ModernConveniences
online version:
schema: 2.0.0
---

# Trace-VariableScope

## SYNOPSIS
Returns details about a variable by name in all available scopes.

## SYNTAX

```
Trace-VariableScope [-Name] <String> [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
{{ Fill in the Description }}

## EXAMPLES

### EXAMPLE 1
```
Trace-VariableScope result
```

Name   Value       Type           Scope Description Attributes Options Visibility ModuleName
------ -----       ----           ----- ----------- ---------- ------- ---------- ----------
result LocalValue  System.String      1             {}            None     Public
result ScriptValue System.String      2             {}            None     Public
result ScriptValue System.String Global             {}            None     Public

## PARAMETERS

### -Name
The name of the variable to find in all available scopes.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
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

## NOTES

## RELATED LINKS
