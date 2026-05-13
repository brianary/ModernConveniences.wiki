---
external help file: ModernConveniences-help.xml
Module Name: ModernConveniences
online version: https://en.wikipedia.org/wiki/Unix_time
schema: 2.0.0
---

# ConvertTo-Hashset

## SYNOPSIS
Returns a valid and safe filename from a given string.

## SYNTAX

## DESCRIPTION
{{ Fill in the Description }}

## EXAMPLES

### EXAMPLE 1
```
'app*.log' |ConvertTo-FileName
```

app_.log

### EXAMPLE 2
```
' |ConvertTo-FileName -CurrentPlatformOnly
```

one_two-_three_

### EXAMPLE 3
```
'app-${value}.config' |ConvertTo-FileName Ascii -ExcludeChars '%','$','{','}','`'
```

app-_value_.config

## PARAMETERS

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### System.String containing a filename that may contain invalid characters.
## OUTPUTS

### System.String containing a filename without any invalid characters.
## NOTES

## RELATED LINKS
