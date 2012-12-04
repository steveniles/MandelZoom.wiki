## Mini preview
When you select a screen saver from the drop-down list in Control Panel, it will immediately run the screen saver with the `/p xxxxxxx` command-line argument. The x's will be a number that represents the handle to the mini screen control that the screen saver should run inside.

You'll need a few functions from `user32.dll` to get your screen saver running inside the Control Panel window.
The first is [`GetWindowLongPtr`](http://msdn.microsoft.com/en-us/library/windows/desktop/ms633585.aspx) (for 64-bit programs, [`GetWindowLong`](http://msdn.microsoft.com/en-us/library/windows/desktop/ms633584.aspx) for 32-bit). Call this, passing in the handle for you screen saver's form, and the constant [`GWL_STYLE`](http://msdn.microsoft.com/en-us/library/windows/desktop/ms644898.aspx#GWL_STYLE). This will return a `long` containing flags for the window's style. Use bitwise operators to enable the [`WS_CHILD`](http://msdn.microsoft.com/en-us/library/windows/desktop/ms632600.aspx#WS_CHILD) flag and disable the [`WS_POPUP`](http://msdn.microsoft.com/en-us/library/windows/desktop/ms632600.aspx#WS_POPUP) flag and then pass the `long` back in with [`SetWindowLongPtr`](http://msdn.microsoft.com/en-us/library/windows/desktop/ms644898.aspx)(or [`SetWindowLong`](http://msdn.microsoft.com/en-us/library/windows/desktop/ms633591.aspx) if 32-bit).

After setting the child flag, call [`GetClientRect`](http://msdn.microsoft.com/en-us/library/windows/desktop/ms633503.aspx) with the passed-in handle to get the rectangle for the mini preview control. Set your form's bounds to that rectangle.

Finally, call [`SetParent`](http://msdn.microsoft.com/en-us/library/windows/desktop/ms633541.aspx) to officially make your form a child of the mini preview control. This will embed your screen saver form into the Control Panel window and allow Control Panel to close the form when another screen saver is chosen from the drop-down list, or when the "Settings..." or "Preview" buttons are clicked.

Note that setting your form's opacity to anything other than 100% while running in the mini preview will cause an exception.

## Settings
When you click "Settings..." in Control Panel, it will terminate the mini preview and run the screen saver with the `/c:xxxxxxx` command-line argument. The x's will be a number representing the handle to the Control Panel window.

You'll need to call [`SetWindowLongPtr`](http://msdn.microsoft.com/en-us/library/windows/desktop/ms644898.aspx) (or [`SetWindowLong`](http://msdn.microsoft.com/en-us/library/windows/desktop/ms633591.aspx) for 32-bit programs) in `user32.dll` with the [`GWLP_HWNDPARENT`](http://msdn.microsoft.com/en-us/library/windows/desktop/ms633585.aspx#GWLP_HWNDPARENT) constant and the handles for both your form and the Control Panel window. Despite the constant's name, this doesn't set your form's parent, it sets the owner. This causes Control Panel to wait for your settings dialog form to close before accepting any focus.