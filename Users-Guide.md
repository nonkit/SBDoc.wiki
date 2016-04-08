# SBDoc 0.2b Users Guide
2016-04-09

This command creates HTML document from Small Basic source file.
## System Requirement
- Windows XP or later
- .NET Framework 4.5 or later

## Setup
- Download and unzip [SBDoc02b.zip](https://github.com/nonkit/SBDoc/releases/tag/v0.2b)

## Usage
- Run SBDoc.exe in command prompt as following syntax. Output file dest\index.html will be generated.
- Help will be displayed if there are any syntax error.
- HTML can be displayed with command "call dest\index.html".

```
SBDoc [/S] src /O out
  /S     Searchs sub folders.
  src    Source folder.
  /O out Output folder.
```

![Screen shot of SBDoc help](https://github.com/nonkit/SBDoc/blob/master/img/SBDoc01b.png)
![Screen shot of SBDoc in command prompt](https://github.com/nonkit/SBDoc/blob/master/img/SBDoc01b2.png)
![Screen shot of output HTML](https://github.com/nonkit/SBDoc/blob/master/img/SBDoc02out.png)