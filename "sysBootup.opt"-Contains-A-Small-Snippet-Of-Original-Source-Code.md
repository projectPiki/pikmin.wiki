For reasons we are unable to explain, the file "sysBootup.opt" (specifically the one from USA rev 0, USA rev 1, and PAL) leaked a small snippet of the original source code from the file "ageGadgetOptionBox.cpp" (TODO: confirm).  The excerpt starts in the middle of `void AgeGadgetOptionBox::invoke()` (TODO: confirm) and continues until what is stated to be the end of the file.

```cpp
e = ageNode->pr->service;
			conn->invoke(out, this);
			
			UIWindow *serverWin = (UIWindow *)nodeMgr->findNode("AtxServer");
			if(serverWin) {
				SendMessage(serverWin->wnd, WM_COMMAND, IDM_ATTACH_SERVICE, (LPARAM)conn);
				}
			}
		}

	invalidateRect();
	}

/*-------------------------------------------------------------------------------------*/
void AgeGadgetOptionBox::finishCall(bool refr, bool refs) {
	if(refr) {
		((AgeViewLeaf *)currNode)->refreshNode(propsheet->sectionPtr->handle);

		ageNode->pr->service->stream->writeInt(CALL_GENAGE);
		ageNode->pr->service->stream->writeInt(propsheet->sectionPtr->handle);

		SendMessage(((UIWindow *)propsheet->avt->Parent())->wnd, WM_CLOSE, 0, 0);
		return;
		}

	if(refs) {
		PRINT("refreshing section with parent = %s\n", currSection->name);
		currSection->handleNameClick(NULL, 0, 0);
		}

	invalidateRect();
	}

/*-------------------------------------------------------------------------------------*/
void AgeNodeOptionBox::initialise(char *c, int t, int h, AtxService *service) {
	AgeNode::initialise(c, t, h, service);

	OptionBoxPropEvent *obpr = new OptionBoxPropEvent(service, handle);
	obpr->read(service->stream);

	sizeWidth = service->stream->readInt();

	for(int i = 0;i < 256;i++) {
		if(service->stream->readInt() == 0) break;
		String n = service->stream->readString();
		int on = service->stream->readInt();

		if(on == obpr->val) obpr->currItem = i;

		obpr->flags[i] = new FlagBit(n, on, 1);
		}
	obpr->numItems = i;

	pr = obpr;
	}

/*- End of File -----------------------------------------------------------------------*/
```

There are multiple interesting observations that can be made from this peek into the development environment of Pikmin 1:
- Across the entire code snippet...
  - Tabs, not spaces, were used for indentation (disgusting).
  - Curly braces were written in the [Ratliff](https://en.wikipedia.org/wiki/Indentation_style#Ratliff) style, or at least they were by this particular programmer (befuddling).
  - C-Style casts were preferred over C++'s `static_cast` (what a shame).
  - Pointer declarations put asterisk touching the name, not the type (disagreeable).
  - While not demonstrated, the horizontal line comments seem to imply that the original coding style had a line length limit of 90 columns.  Then again, knowing some of the insanely long single statements that exist elsewhere in the codebase, that seems unlikely.
  - Unlike our decompiled classes, [hungarian notation](https://en.wikipedia.org/wiki/Hungarian_notation) to differentiate member variables was not used.  We already knew this from several print statements around the rest of the codebase, so this is only further confirmation.
- In `AgeGadgetOptionBox::finishCall`...
  - A macro or enum `CALL_GENAGE` can be seen.  By cross-referencing this function in plugAtxServer.dll, we can see that this constant had the value `202`.  At the time of writing, this value's name is not yet documented in ["Age.h"](/projectPiki/pikmin/blob/main/include/Age.h)
  - A preprocessor macro `PRINT` can be seen.  By cross-referencing against this function in plugAtxServer.dll, we can see that this spot calls a static `_Print` function which uses the prefix "AgeGadgetOptionBox".  Our decompiled codebase reproduces this `PRINT` macro in the header ["DebugLog.h"](/projectPiki/pikmin/blob/main/include/DebugLog.h).  It follows that the macros used to conditionally compile calls to `_Error` and `_bugPrint` would be named `ERROR` and `BUGPRINT` respectively.  However, to my knowledge, we have no confirmation regarding those two.
  - Unlike our codebase which defines the C++11 keyword `nullptr` for modernity, the original codebase was very much product of the C++98 times and still uses `NULL`.  Of course, why wouldn't it be?
- In `AgeNodeOptionBox::initialise`...
  - The loop variable `i` is hoisted out of the block scope of the `for` loop and is used after the `for` loop concludes (`obpr->numItems = i`).  This is pre-standard C++ behavior exhibited by MSVC 6.0, the compiler used for the Win32 builds of Pikmin 1.