---
external help file: GitHelpers-help.xml
Module Name: GitHelpers
online version:
schema: 2.0.0
---

# Remove-RemoteGitBranch

## SYNOPSIS
Removes a branch from a remote repository

## SYNTAX

```
Remove-RemoteGitBranch [-Branch] <String> [<CommonParameters>]
```

## DESCRIPTION
Removes a branch from a remote repository

## EXAMPLES

### EXAMPLE 1
```
Remove-RemoteGitBranch -Branch feature/add-new-widget
```

### EXAMPLE 2
```
Remove-RemoteGitBranch -Branch GH1234 -Confirm:$false
```

## PARAMETERS

### -Branch
The branch to delete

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

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES

## RELATED LINKS
