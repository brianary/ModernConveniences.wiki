---
external help file: ModernConveniences-help.xml
Module Name: ModernConveniences
online version: https://learn.microsoft.com/dotnet/api/system.management.automation.language.parser.parsefile
schema: 2.0.0
---

# Select-ScriptCommands

## SYNOPSIS
Returns the commands used by the specified script.

## SYNTAX

```
Select-ScriptCommands [[-Path] <String>] [-CommandType <CommandTypes>] [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

## DESCRIPTION
{{ Fill in the Description }}

## EXAMPLES

### EXAMPLE 1
```
Select-ScriptCommands Select-ScriptCommands.ps1 |Format-Table -AutoSize
```

CommandName        CommandType Tokens
-----------        ----------- ------
ForEach-Object          Cmdlet {ForEach-Object}
Get-Command             Cmdlet {Get-Command}
Get-ScriptCommands      Filter {Get-ScriptCommands}
Group-Object            Cmdlet {Group-Object}
Out-Null                Cmdlet {Out-Null}
Resolve-Path            Cmdlet {Resolve-Path}
Where-Object            Cmdlet {Where-Object, Where-Object}

## PARAMETERS

### -Path
A script file path (wildcards are accepted).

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

### -CommandType
Specifies the types of commands that this cmdlet gets.

```yaml
Type: CommandTypes
Parameter Sets: (All)
Aliases: Type
Accepted values: Alias, Function, Filter, Cmdlet, ExternalScript, Application, Script, Configuration, All

Required: False
Position: Named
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

### System.String containing the path to a script file to parse.
## OUTPUTS

### System.Management.Automation.PSCustomObject with these properties:
### * CommandName: The text used as the name of the command.
### * CommandType: The specific kind of command.
### * Tokens: A System.Management.Automation.Language.Token list, each containing an Extent
###   (System.Management.Automation.Language.IScriptExtent) value for where this command was found.
## NOTES

## RELATED LINKS

[https://learn.microsoft.com/dotnet/api/system.management.automation.language.parser.parsefile](https://learn.microsoft.com/dotnet/api/system.management.automation.language.parser.parsefile)

[Get-Command]()

