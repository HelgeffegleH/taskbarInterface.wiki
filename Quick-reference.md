# All methods

* [Attach](https://github.com/HelgeffegleH/taskbarInterface/wiki/Documentation#attach)
* [Buttons](https://github.com/HelgeffegleH/taskbarInterface/wiki/Quick-reference#button-methods)
* [Progress bar](https://github.com/HelgeffegleH/taskbarInterface/wiki/Quick-reference#progress-bar-methods)
* [Taskbar icon](https://github.com/HelgeffegleH/taskbarInterface/wiki/Quick-reference#taskbar-icon-methods)
* [Thumbnail preview](https://github.com/HelgeffegleH/taskbarInterface/wiki/Documentation#thumbnail-and-peek-preview)
* [Templates](https://github.com/HelgeffegleH/taskbarInterface/wiki/Quick-reference#template-methods)
* [Misc](https://github.com/HelgeffegleH/taskbarInterface/wiki/Quick-reference#misc)

## Attach
**[Attach docs](https://github.com/HelgeffegleH/taskbarInterface/wiki/Documentation#attach)**
```autohotkey
tbi := new taskbarInterface(hWnd [, callbackFunction:=""])
```

## Button methods

**[Button docs](https://github.com/HelgeffegleH/taskbarInterface/wiki/Documentation#button-methods)**

	showButton(n)
	hideButton(n)	
	disableButton(n)
	enableButton(n) 
	[nIL:=] addToImageList(bitmap)
	setButtonImage(n,nIL)
	setButtonIcon(n,hIcon)
	queryButtonIconSize()
	setButtonToolTip(n,text:="")
	dismissPreviewOnButtonClick(n,dismiss:=true)
	removeButtonBackground(n)
	reAddButtonBackground(n)
	setButtonNonInteractive(n)
	setButtonInteractive(n)
	setButtonCallback(onButtonClickFunction:="")

## Progress bar methods

**[Progress docs](https://github.com/HelgeffegleH/taskbarInterface/wiki/Documentation#progress-bar)**

	setProgress(value:=0) ; 0-100
	SetProgressType(type:="Normal") 			; Green, red, yellow, INDETERMINATE
	setTaskbarIconColor(color:="off")			; Sets the background color, behind the taskbar icon
	flashTaskbarIcon(color:="off", nFlashes:=5, flashTime:=250, offTime:=250)


## Taskbar icon methods

**[Icon docs](https://github.com/HelgeffegleH/taskbarInterface/wiki/Documentation/#icons)**
	
	setTaskbarIcon(smallIconHandle,bigIconHandle:="")	; Change the (big) taskbar icon, and the (small) window caption icon
	setOverlayIcon(hIcon:=0,text:="") 			; Puts a small icon over the taskbar icon.

	
## Thumbnail and peek preview methods

**[Preview docs](https://github.com/HelgeffegleH/taskbarInterface/wiki/Documentation#thumbnail-and-peek-preview)**

	enableCustomThumbnailPreview(bitmapOrBitmapFunc,rate:=0, autoDeleteBitmap:=true, addBorder:=false)
	disableCustomThumbnailPreview()

	enableCustomPeekPreview(bitmapOrBitmapFunc,rate:=0,x:="",y:="",autoDeleteBitmap:=true, addBorder:=false)
	disableCustomPeekPreview()

	setThumbnailClip(left:="",top:="",right:="",bottom:="")	; Clip  the default thumbnail preview
	disallowPeek()
	allowPeek()	
	excludeFromPeek()
	unexcludeFromPeek()

## Template methods.

**[Template docs](https://github.com/HelgeffegleH/taskbarInterface/wiki/Documentation#templates)**

	makeTemplate(templateFunction,WinTitle:="",excludeWinTitle:="") 
	removeTemplate(n)

## Misc.

**[Misc docs](https://github.com/HelgeffegleH/taskbarInterface/wiki/Documentation#misc)**

	restoreTaskbar()
	stopThisButtonMonitor()
	stopAllButtonMonitor()
	restartThisButtonMonitor()
	exemptFromHook()
	unexemptFromHook()
	getLastError()
	clearAll(exiting:=false)
	stopAllButtonMonitor()
	restartAllButtonMonitor()
