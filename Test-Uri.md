---
external help file: ModernConveniences-help.xml
Module Name: ModernConveniences
online version: https://en.wikipedia.org/wiki/Magic_number_(programming)
schema: 2.0.0
---

# Test-Uri

## SYNOPSIS
Determines whether a string is a valid URI.

## SYNTAX

### __AllParameterSets (Default)
```
Test-Uri [-InputObject] <String> [[-UriKind] <UriKind>] [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

### IsDefaultPort
```
Test-Uri [-InputObject] <String> [[-UriKind] <UriKind>] [-IsDefaultPort] [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

### IsFile
```
Test-Uri [-InputObject] <String> [[-UriKind] <UriKind>] [-IsFile] [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

### IsLoopback
```
Test-Uri [-InputObject] <String> [[-UriKind] <UriKind>] [-IsLoopback] [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

### IsUnc
```
Test-Uri [-InputObject] <String> [[-UriKind] <UriKind>] [-IsUnc] [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

## DESCRIPTION
{{ Fill in the Description }}

## EXAMPLES

### EXAMPLE 1
```
Test-Uri http://example.org
```

True

### EXAMPLE 2
```
Test-Uri 0
```

False

### EXAMPLE 3
```
Test-Uri https://webcoder.info/wps-to-psc.html -IsDefaultPort
```

True

## PARAMETERS

### -InputObject
The string to test.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -UriKind
What kind of URI to test for: Absolute, Relative, or RelativeOrAbsolute.

```yaml
Type: UriKind
Parameter Sets: (All)
Aliases:
Accepted values: RelativeOrAbsolute, Absolute, Relative

Required: False
Position: 2
Default value: Absolute
Accept pipeline input: False
Accept wildcard characters: False
```

### -IsDefaultPort
Indicates $true should be returned if the URI specifies a default port, $false otherwise.

```yaml
Type: SwitchParameter
Parameter Sets: IsDefaultPort
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -IsFile
Indicates $true should be returned if the URI is a file: URI, $false otherwise.

```yaml
Type: SwitchParameter
Parameter Sets: IsFile
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -IsLoopback
Indicates $true should be returned if the URI references the localhost, $false otherwise.

```yaml
Type: SwitchParameter
Parameter Sets: IsLoopback
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -IsUnc
Indicates $true should be returned if the URI is a UNC path, $false otherwise.

```yaml
Type: SwitchParameter
Parameter Sets: IsUnc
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

### System.String value to test for a valid URI format.
## OUTPUTS

### System.Boolean indicating that the string can be parsed as a URI.
## NOTES

## RELATED LINKS
