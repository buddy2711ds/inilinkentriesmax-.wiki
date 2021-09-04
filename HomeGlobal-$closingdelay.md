$sMessage = "Hold down Ctrl or Shift to choose multiple files. (Do not add link files !)"
Const $2crlf = @CRLF & @CRLF

Global $txt_mainform = "|", $txt_styleform = "|", $nr_mainform = -2, $nr_styleform = -2
Global $a_mainform[$inimainformentriesmax], $a_style[$inistyleentriesmax]

Global $closingdelay = 1000, $closecounter = 0, $TimeHandle = TimerInit(), $TimeDiff = TimerDiff($TimeHandle)

; Add standard system bitmaps
_GUICtrlToolbar_AddBitmap($ToolBar1, 1, -1, $IDB_STD_LARGE_COLOR)

; Add buttons
_GUICtrlToolbar_AddButton($ToolBar1, $e_idNew, $STD_FILENEW)
_GUICtrlToolbar_AddButton($ToolBar1, $e_idOpen, $STD_FILEOPEN)
_GUICtrlToolbar_AddButtonSep($ToolBar1, 12)
_GUICtrlToolbar_AddButton($ToolBar1, $e_idSave, $STD_FILESAVE)
_GUICtrlToolbar_AddButtonSep($ToolBar1, 24)
_GUICtrlToolbar_AddButton($ToolBar1, $e_idPreview, $STD_PRINTPRE)
_GUICtrlToolbar_AddButtonSep($ToolBar1, 520)
_GUICtrlToolbar_AddButton($ToolBar1, $e_idAbout, $STD_PROPERTIES)
GUICtrlSetLimit($L_File, 1500)       ; to limit horizontal scrolling
