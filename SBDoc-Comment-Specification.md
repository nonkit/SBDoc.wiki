# SBDoc Comment Specification
Version 0.5.05

[SBDoc](https://github.com/nonkit/SBDoc) is a project for a tool to generate document from Small Basic source code, like JSDoc or CppDoc.  SBDoc will parse keywords in comments in Small Basic source.  Some of keywords are used in [Program Database](https://github.com/nonkit/ProgramDB).
## Keywords
These keywords are case insensitive.

**Version**<br>
**Copyright**<br>
**Repository**<br>
**Challenge**<br>
**Program ID**<br>
**Last update**<br>
**param**<br>
**return**

## Sample Comments
```
' Program Database
' Version 0.7b
' Copyright © 2014-2017 Nonki Takahashi.  The MIT License.
' Repository https://github.com/nonkit/ProgramDB
' Program ID HMK932-2
' Last update 2017-05-20

Sub Compare
  ' Compare numbers or texts
  ' param text1, text2
  ' return eq = "True" if text1 = text2
EndSub

Sub UnselectLine
  ' Unselect line
  ' param lOp - left operation "", "AND" or "OR"
  ' param i - index of line array
  ' return line[i](i) - "" if unselected
EndSub
```
## Credits
IntellisenseSubroutine.png (telephone icon)<br>
Copyright © 2008-2015 Microsoft Corporation.  All rights reserved.<br>
See more [details](https://gallery.technet.microsoft.com/Small-Basic-Promotion-e663f553). 

## Sample Output
___
# .\ProgramDB.sb
## Program Information
<table>
  <tr><td><b>Title</b></td><td>Program Database</td></tr>
  <tr><td><b>Version</b></td><td>0.7b</td></tr>
  <tr><td><b>Copyright</b></td><td>© 2014-2017 Nonki Takahashi.  The MIT License.</td></tr>
  <tr><td><b>Repository</b></td><td><a href="https://github.com/nonkit/ProgramDB">https://github.com/nonkit/ProgramDB</a></td></tr>
  <tr><td><b>Program ID</b></td><td><a href="http://smallbasic.com/program/?HMK932-2">HMK932-2</a></td></tr>
  <tr><td><b>Last update</b></td><td>2017-05-21</td></tr>
</table>

## Subroutines
| **subroutine** | **description** |
| --- | --- |
| [Compare()](#compare) | Compare numbers or texts |
| [UnselectLine()](#unselectline) | Unselect line |

![](IntellisenseSubroutine.png)

### Compare()
Compare numbers or texts
<dl>
  <dt>Parameters</dt>
  <dd><b>text1</b><br>(description)</dd>
  <dd><b>text2</b><br>(description)</dd>

  <dt>Returns</dt>
  <dd><b>eq</b><br>"True" if text1 = text2</dd>
</dl>

___

![](IntellisenseSubroutine.png)

### UnselectLine()
Unselect line
<dl>
  <dt>Parameters</dt>
  <dd><b>lOp</b><br>left operation "", "AND" or "OR"</dd>
  <dd><b>i</b><br>index of line array</dd>

  <dt>Returns</dt>
  <dd><b>line[i]</b><br>"" if unselected</dd>
</dl>

___