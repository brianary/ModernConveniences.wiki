---
external help file: ModernConveniences-help.xml
Module Name: ModernConveniences
online version: https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_scopes#modules
schema: 2.0.0
---

# Import-Variables

## SYNOPSIS
Creates local variables from a data row or dictionary (hashtable).

## SYNTAX

```
Import-Variables [-InputObject] <PSObject> [-MemberType <PSMemberTypes>] [-SessionState <SessionState>]
 [-Global] [-Private] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
{{ Fill in the Description }}

## EXAMPLES

### EXAMPLE 1
```
[^"]+)"\)') {Import-Variables $Matches}
```

Copies $Matches.TypeGuid to $TypeGuid if a match is found.

### EXAMPLE 2
```
Import-Csv |ForEach-Object {$_ |Import-Variables; Write-Host "Properties: $Name $Id $Description"}
```

Copies field values into $ProductID, $Name, and $ListPrice.

### EXAMPLE 3
```
Invoke-RestMethod https://api.github.com/ |Import-Variables -Global ; Invoke-RestMethod $emojis_url
```

Sets variables from the fields returned by the web service: $current_user_url, $emojis_url, &c.
Then fetches the list of GitHub emojis.

## PARAMETERS

### -InputObject
A hash of string names to any values to set as variables,
or a DataRow or object with properties to set as variables.
Works with DataRows.

```yaml
Type: PSObject
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -MemberType
The type of object members to convert to variables.

```yaml
Type: PSMemberTypes
Parameter Sets: (All)
Aliases: Type
Accepted values: AliasProperty, CodeProperty, Property, NoteProperty, ScriptProperty, PropertySet, Method, CodeMethod, ScriptMethod, Methods, ParameterizedProperty, MemberSet, Event, Dynamic, InferredProperty, Properties, All

Required: False
Position: Named
Default value: Properties
Accept pipeline input: False
Accept wildcard characters: False
```

### -SessionState
The SessionState object to use to import the variables.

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
Specifies to create the variables within the global scope.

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

### -Private
Indicates that created variables should be hidden from child scopes.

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

### System.Collections.IDictionary with keys and values to import as variables,
### or System.Management.Automation.PSCustomObject with properties to import as variables.
## OUTPUTS

### System.Void
## NOTES

## RELATED LINKS

[https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_scopes#modules](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_scopes#modules)

[https://github.com/PowerShell/PowerShell/issues/27614](https://github.com/PowerShell/PowerShell/issues/27614)

[https://learn.microsoft.com/dotnet/api/system.management.automation.engineintrinsics](https://learn.microsoft.com/dotnet/api/system.management.automation.engineintrinsics)

[https://learn.microsoft.com/dotnet/api/system.management.automation.pscmdlet](https://learn.microsoft.com/dotnet/api/system.management.automation.pscmdlet)

[https://learn.microsoft.com/dotnet/api/system.management.automation.sessionstate](https://learn.microsoft.com/dotnet/api/system.management.automation.sessionstate)

[https://learn.microsoft.com/dotnet/api/system.management.automation.psvariableintrinsics.set](https://learn.microsoft.com/dotnet/api/system.management.automation.psvariableintrinsics.set)

