---
external help file: ModernConveniences-help.xml
Module Name: ModernConveniences
online version:
schema: 2.0.0
---

# Add-ParameterDefault

## SYNOPSIS
Appends or creates a value to use for the specified cmdlet parameter to use when one is not specified.

## SYNTAX

```
Add-ParameterDefault [-CommandName] <String> [-ParameterName] <String> [-Value] <Object>
 [-SessionState <SessionState>] [-Global] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
This conveniently sets cmdlet defaults.

## EXAMPLES

### EXAMPLE 1
```
Add-ParameterDefault epcsv nti $true -Scope Global
```

Establishes that the -NoTypeInformation param of the Export-Csv cmdlet will be true if not otherwise specified,
globally for the PowerShell session.

### EXAMPLE 2
```
Add-ParameterDefault Select-Xml Namespace @{svg = 'http://www.w3.org/2000/svg'}
```

Adds the SVG namespace to any existing namespaces used by Select-Xml when none are given explicitly.

## PARAMETERS

### -CommandName
The name of a cmdlet, function, script, or alias to include a default parameter value for.

```yaml
Type: String
Parameter Sets: (All)
Aliases: CmdletName

Required: True
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ParameterName
The name or alias of the parameter to include a default value for.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Value
The value to include as a default.

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: True
Position: 3
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -SessionState
The SessionState object to use to access the variables.

```yaml
Type: SessionState
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: $ExecutionContext.SessionState.Module.GetVariableFromCallersModule('PSCmdlet')?.Value?.SessionState
Accept pipeline input: False
Accept wildcard characters: False
```

### -Global
Affects the global parameter defaults.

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

### System.Object containing a default value to include.
## OUTPUTS

### System.Void
## NOTES

## RELATED LINKS

[Stop-ThrowError]()

[Get-Command]()

[about_Scopes]()

