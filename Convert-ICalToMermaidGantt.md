---
external help file: ModernConveniences-help.xml
Module Name: ModernConveniences
online version: https://datatracker.ietf.org/doc/html/rfc5545
schema: 2.0.0
---

# Convert-ICalToMermaidGantt

## SYNOPSIS
Imports iCal events and converts them into a Mermaid Gantt chart for each day, sectioned by location.

## SYNTAX

```
Convert-ICalToMermaidGantt [[-Id] <String>] [-Title] <String> [[-Location] <String>] [[-Url] <Uri>]
 [-Start] <Object> [-End] <Object> [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
{{ Fill in the Description }}

## EXAMPLES

### EXAMPLE 1
```
ImportIcal\Import-Calendar -String (Invoke-RestMethod https://spokanefilmfestival.org/events/?ical=1) |Select-Object -ExpandProperty Events |Convert-ICalToMermaidGantt
```

---
displayMode: compact
---
gantt
title Saturday March 7, 2026
dateFormat HH:mm
axisFormat %H:%M
tickInterval 1hour
todayMarker off
...

## PARAMETERS

### -Id
{{ Fill Id Description }}

```yaml
Type: String
Parameter Sets: (All)
Aliases: Uid

Required: False
Position: 1
Default value: (New-Guid).ToString('D')
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Title
{{ Fill Title Description }}

```yaml
Type: String
Parameter Sets: (All)
Aliases: Summary

Required: True
Position: 2
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Location
{{ Fill Location Description }}

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Url
{{ Fill Url Description }}

```yaml
Type: Uri
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Start
{{ Fill Start Description }}

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: True
Position: 5
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -End
{{ Fill End Description }}

```yaml
Type: Object
Parameter Sets: (All)
Aliases:

Required: True
Position: 6
Default value: None
Accept pipeline input: True (ByPropertyName)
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

### Any object with these properties:
### * Id: [string] A unique identifier for the event.
### * Title: [string] Required. The name of the event.
### * Location: [string] Where the event is held
### * Url: [uri] A link to more information about the event.
### * Start: When the event begins, as a DateTime, string, or Ical.Net.DataTypes.CalDateTime.
### * End: When the event concludes, as a DateTime, string, or Ical.Net.DataTypes.CalDateTime.
## OUTPUTS

### System.String containing a Mermaid Gantt chart for the day.
## NOTES

## RELATED LINKS

[https://datatracker.ietf.org/doc/html/rfc5545](https://datatracker.ietf.org/doc/html/rfc5545)

[https://mermaid.js.org/syntax/gantt.html](https://mermaid.js.org/syntax/gantt.html)

[New-Guid]()

[Get-Date]()

