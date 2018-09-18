Option name and values

Description

Option name:  
`appendTo`  
  
Default value:  
`"body"`  
  
Allowed values:  
selector  
jQuery object

Element to which window should be appended.

Option name:  
`buttons`  
  
Default value:  
`[]`  
  
Allowed values:  
array of objects representing each button config

Buttons that should be appended to bottom of the window. See related demo for details on implementation.

Related demo:  
[Window buttons](../demos/technical/windowButtons.html)

Option name:  
`closable`  
  
Default value:  
`true`  
  
Allowed values:  
`false`  
`true`

Whether user can close window.

This option does not affect behaviour of API method [close](#method-close).

Related options:  
[closeOnEscape](#option-closeOnEscape)  
[maximizable](#option-maximizable)  
[minimizable](#option-minimizable)

Related method:  
[close](#method-close)

Related events:  
[beforeClose](#event-beforeClose)  
[close](#event-close)

Related demo:  
[Unclosable window](../demos/technical/windowUnclosable.html)

Option name:  
`closeOnEscape`  
  
Default value:  
`false`  
  
Allowed values:  
`false`  
`true`

Specifies whether the dialog should close when it has focus and the user presses the escape (ESC) key.

Related option:  
[closable](#option-closable)

Related method:  
[close](#method-close)

Option name:  
`confirmClose`  
  
Default value:  

    {
    	confirm       : false,
    	modal         : false,
    	minimizable   : true,
    	no            : null,
    	noLocalized   : "confirmCloseNo",
    	text          : null,
    	textLocalized : "confirmCloseText",
    	title         : null,
    	titleLocalized: "confirmCloseTitle",
    	yes           : null,
    	yesLocalized  : "confirmCloseYes"
    },

  
Allowed values:  
object with keys exactly as shown above

This object hold configuration for confirmClose functionality. See detailed options for more information.

Details:  
[confirmClose.confirm](#option-confirmClose.confirm)  
[confirmClose.modal](#option-confirmClose.modal)  
[confirmClose.minimizable](#option-confirmClose.minimizable)  
[confirmClose.no](#option-confirmClose.no)  
[confirmClose.noLocalized](#option-confirmClose.noLocalized)  
[confirmClose.text](#option-confirmClose.text)  
[confirmClose.textLocalized](#option-confirmClose.textLocalized)  
[confirmClose.title](#option-confirmClose.title)  
[confirmClose.titleLocalized](#option-confirmClose.titleLocalized)  
[confirmClose.yes](#option-confirmClose.yes)  
[confirmClose.yesLocalized](#option-confirmClose.yesLocalized)

Confirm close window inherit most of it's options from parent window.

Related method:  
[confirmCloseWindow](#method-confirmCloseWindow)

Related demo:  
[Confirm close functionality](../demos/functional/windowConfirmClose.html)

Option name:  
`confirmClose.confirm`  
  
Default value:  
`false`  
  
Allowed values:  
`false`  
`true`

Specifies whether the confirmClose functionality should be on.

When it's on, a window will appear when user want to close window, asking if he's sure.

From API point of view, when confirmClose is on, calling `$( ".window" ).window( "close" )` will trigger confirm close window. Calling `$( ".window" ).window( "close" )` again will close window for good. Calling `$( ".window" ).window( "destroy" )` will bypass confirmClose functionality.

Related demo:  
[Confirm close functionality](../demos/functional/windowConfirmClose.html)

Option name:  
`confirmClose.modal`  
  
Default value:  
`false`  
  
Allowed values:  
`false`  
`true`

Specifies whether the confirm close window should be [modal](#option-modal).

Related demo:  
[Confirm close functionality](../demos/functional/windowConfirmClose.html)

Option name:  
`confirmClose.minimizable`  
  
Default value:  
`false`  
  
Allowed values:  
`false`  
`true`

Specifies whether the confirm close window should be [minimizable](#option-minimizable).

Related demo:  
[Confirm close functionality](../demos/functional/windowConfirmClose.html)

Option name:  
`confirmClose.no`  
  
Default value:  
`null`  
  
Allowed values:  
`null`  
string

Button label for "no" button.

If both [confirmClose.no](#option-confirmClose.no) and [confirmClose.noLocalized](#option-confirmClose.noLocalized) are not equal to `null`, the first one will be used.

Related demo:  
[Confirm close functionality](../demos/functional/windowConfirmClose.html)

Option name:  
`confirmClose.noLocalized`  
  
Default value:  
`"confirmCloseNo"`  
  
Allowed values:  
`null`  
string equal to key name in dictionary

Dictionary key for label for "no" button.

If both [confirmClose.no](#option-confirmClose.no) and [confirmClose.noLocalized](#option-confirmClose.noLocalized) are not equal to `null`, the first one will be used.

Related demo:  
[Confirm close functionality](../demos/functional/windowConfirmClose.html)

Option name:  
`confirmClose.text`  
  
Default value:  
`null`  
  
Allowed values:  
`null`  
string

Confirm close window body, typically containing question about whether user is positive about closing a window.

If both [confirmClose.text](#option-confirmClose.text) and [confirmClose.textLocalized](#option-confirmClose.textLocalized) are not equal to `null`, the first one will be used.

Related demo:  
[Confirm close functionality](../demos/functional/windowConfirmClose.html)

Option name:  
`confirmClose.textLocalized`  
  
Default value:  
`"confirmCloseText"`  
  
Allowed values:  
`null`  
string equal to key name in dictionary

Dictionary key for confirm close window body, typically containing question about whether user is positive about closing a window.

If both [confirmClose.text](#option-confirmClose.text) and [confirmClose.textLocalized](#option-confirmClose.textLocalized) are not equal to `null`, the first one will be used.

Related demo:  
[Confirm close functionality](../demos/functional/windowConfirmClose.html)

Option name:  
`confirmClose.title`  
  
Default value:  
`null`  
  
Allowed values:  
`null`  
string

Confirm close window title.

If both [confirmClose.title](#option-confirmClose.title) and [confirmClose.titleLocalized](#option-confirmClose.titleLocalized) are not equal to `null`, the first one will be used.

Related demo:  
[Confirm close functionality](../demos/functional/windowConfirmClose.html)

Option name:  
`confirmClose.titleLocalized`  
  
Default value:  
`"confirmCloseText"`  
  
Allowed values:  
`null`  
string equal to key name in dictionary

Dictionary key for confirm close window title.

If both [confirmClose.title](#option-confirmClose.title) and [confirmClose.titleLocalized](#option-confirmClose.titleLocalized) are not equal to `null`, the first one will be used.

Related demo:  
[Confirm close functionality](../demos/functional/windowConfirmClose.html)

Option name:  
`confirmClose.yes`  
  
Default value:  
`null`  
  
Allowed values:  
`null`  
string

Button label for "yes" button.

If both [confirmClose.yes](#option-confirmClose.yes) and [confirmClose.yesLocalized](#option-confirmClose.yesLocalized) are not equal to `null`, the first one will be used.

Related demo:  
[Confirm close functionality](../demos/functional/windowConfirmClose.html)

Option name:  
`confirmClose.yesLocalized`  
  
Default value:  
`"confirmCloseNo"`  
  
Allowed values:  
`null`  
string equal to key name in dictionary

Dictionary key for label for "yes" button.

If both [confirmClose.yes](#option-confirmClose.yes) and [confirmClose.yesLocalized](#option-confirmClose.yesLocalized) are not equal to `null`, the first one will be used.

Related demo:  
[Confirm close functionality](../demos/functional/windowConfirmClose.html)

Option name:  
`containment`  
  
Default value:  
`"inherit"`  
  
Allowed values:  
`"inherit"`  
`"viewport"`  
`"visible"`

Defines containment for window. Three values are possible:

*   `"inherit"` means that value of this option will be inherited from [windowsContainment](window.html#windowsContainment) option value of a taskbar this window is bound to.
*   `"viewport"` means that existing taskbars (with [autoHide](#option-autoHide) set to `false`) will define boundaries in which window will exist.
*   `"visible"` means that existing taskbars (with [autoHide](#option-autoHide) set to `false`) will define boundaries in which window draggable handle will be accessible, giving ability to move it almost out of sight, but not to a point where is becomes unusable.

Option name:  
`draggable`  
  
Default value:  
`true`  
  
Allowed values:  
`false`  
`true`

If set to `true`, the window will be draggable by the titlebar. Requires the [jQuery UI Draggable widget](http://api.jqueryui.com/draggable/) to be included, otherwise draggable functionality will be skipped, but window will be initialized.

Related events:  
[dragStart](#event-dragStart)  
[drag](#event-drag)  
[dragStop](#event-dragStop)

Option name:  
`durations`  
  
Default value:  

    {
    	maximize: "default",
    	minimize: "default",
    	restore : "default",
    	show    : "default"
    },

  
Allowed values:  
object with keys exactly as shown above

This is a object holding various animation durations. Every key in this object is responsible for duration of one particular animation. See detailed options for more information.

**Note:** Changing duration when animation is in progress will not change duration of this animation. This is the intended behaviour. If you need to end animation immediately, use [maximize](#method-maximize), [minimize](#method-minimize), [restore](#method-restore), or [show](#method-show) methods with a parameter `false`.

Details:  
[durations.maximize](#option-durations.maximize)  
[durations.minimize](#option-durations.minimize)  
[durations.restore](#option-durations.restore)  
[durations.show](#option-durations.show)

Related demo:  
[Window flow](../demos/technical/windowFlow.html)

Option name:  
`durations.maximize`  
  
Default value:  
`"default"`  
  
Allowed values:  
[valid value for jQuery UI Tooltip's "hide" options](//api.jqueryui.com/tooltip/#option-hide)  
`false` for no animation

How much should window maximize take. This applies to user interactions and calling method [maximize](#method-maximize) without parameters.

Related methods:  
[maximize](#method-maximize)  
[maximized](#method-maximized)  
[maximizing](#method-maximizing)

Related demo:  
[Window durations](../demos/functional/windowDurations.html)

Option name:  
`durations.minimize`  
  
Default value:  
`"default"`  
  
Allowed values:  
[valid value for jQuery UI Tooltip's "hide" options](//api.jqueryui.com/tooltip/#option-hide)  
`false` for no animation

How much should window minimize take. This applies to user interactions and calling method [minimize](#method-minimize) without parameters.

Related methods:  
[minimize](#method-minimize)  
[minimized](#method-minimized)  
[minimizing](#method-minimizing)

Related demo:  
[Window durations](../demos/functional/windowDurations.html)

Option name:  
`durations.restore`  
  
Default value:  
`"default"`  
  
Allowed values:  
[valid value for jQuery UI Tooltip's "hide" options](//api.jqueryui.com/tooltip/#option-hide)  
`false` for no animation

How much should window restore take. This applies to user interactions and calling method [restore](#method-restore) without parameters.

Related methods:  
[restore](#method-restore)  
[restored](#method-restored)  
[restoring](#method-restoring)

Related demo:  
[Window durations](../demos/functional/windowDurations.html)

Option name:  
`durations.show`  
  
Default value:  
`"default"`  
  
Allowed values:  
[valid value for jQuery UI Tooltip's "hide" options](//api.jqueryui.com/tooltip/#option-hide)  
`false` for no animation

How much should window show take. This applies to user interactions and calling method [show](#method-show) without parameters.

Related methods:  
[show](#method-show)  
[shown](#method-shown)  
[showing](#method-showing)

Related demo:  
[Window durations](../demos/functional/windowDurations.html)

Option name:  
`embeddedContent`  
  
Default value:  
`false`  
  
Allowed values:  
`false`  
`true`

When window contains embedded content, like iframe, Flash game, or QuickTime video, set this option to true. This will put an overlay over window when it's not [on top](#method-moveToTop), allowing to bring it back to top when it's clicked. Normally, click event would not be propagated from embedded content to DOM.

Styling guide has a section [on this option](stylingGuide.html#window).

Related demo:  
[Window "embeddedContent" option](../demos/functional/windowEmbeddedContent.html)

Option name:  
`group`  
  
Default value:  
`null`  
  
Allowed values:  
`null`  
string

This option allow grouping windows. Windows that share the same `group` option will also share a common window button on taskbar, and the button will open a menu whenever there's more than one window present in the given group.

Group name could be any string, but it's recommended that it contain only [characters that can be safely used in CSS selectors](http://www.w3.org/TR/CSS21/syndata.html#characters) (in short: use letter, numbers, hypens, and underscores, and you'll be fine).

When built-in translations are used, group name can be hidden from user, but if no translations are used, group name will be exposed in button label. Related demo contains the details on implementation.

Related demo:  
[Window groups](../demos/functional/windowGroups.html)

Option name:  
`height`  
  
Default value:  
`"auto"`  
  
Allowed values:  
`"auto"`  
integer

Window height. It can either be calculated automatically (best for most cases) or set explicitly.

This option value is used to set CSS height, not outerHeight.

Related options:  
[maxHeight](#option-maxHeight)  
[minHeight](#option-minHeight)

Option name:  
`icons`  
  
Default value:  

    {
    	close       : "ui-icon-closethick",
    	confirmClose: "ui-icon-help",
    	main        : null,
    	maximize    : "ui-icon-arrow-4-diag",
    	minimize    : "ui-icon-minusthick",
    	restore     : "ui-icon-newwin"
    }

  
Allowed values:  
object with keys exactly as shown above

Details:  
[icons.close](#option-icons.close)  
[icons.confirmClose](#option-icons.confirmClose)  
[icons.main](#option-icons.main)  
[icons.maximize](#option-icons.maximize)  
[icons.minimize](#option-icons.minimize)  
[icons.restore](#option-icons.restore)

Related demos:  
[Icons](../demos/technical/icons.html)  
[famfamfam iconset](../demos/technical/iconsFamfamfam.html)

Option name:  
`icons.close`  
  
Default value:  
`"ui-icon-closethick"`  
  
Allowed values:  
[valid jQuery icon value](//api.jqueryui.com/theming/icons/)  
any custom class name that adds icon

Icon for close button.

This option will have no visible effect if [closable](#option-closable) option is set to `false`.

Option name:  
`icons.confirmClose`  
  
Default value:  
`"ui-icon-help"`  
  
Allowed values:  
[valid jQuery icon value](//api.jqueryui.com/theming/icons/)  
any custom class name that adds icon

Option that's gonna be propagated to [confirmClose](#option-confirmClose) window [`icons.main`](#option-icons.main) option.

This option will have no visible effect [confirmClose functionality](#option-confirmClose.confirm) is not on.

Option name:  
`icons.main`  
  
Default value:  
`null`  
  
Allowed values:  
[valid jQuery icon value](//api.jqueryui.com/theming/icons/)  
any custom class name that adds icon

Main window icon. This icon will be visible in window titlebar and on window button or in window [group](#option-group) menu.

Option name:  
`icons.maximize`  
  
Default value:  
`"ui-icon-arrow-4-diag"`  
  
Allowed values:  
[valid jQuery icon value](//api.jqueryui.com/theming/icons/)  
any custom class name that adds icon

Icon for maximize button for when window is not maximized.

This option will have no visible effect if [maximizable](#option-maximizable) option is set to `false`.

Option name:  
`icons.minimize`  
  
Default value:  
`"ui-icon-minusthick"`  
  
Allowed values:  
[valid jQuery icon value](//api.jqueryui.com/theming/icons/)  
any custom class name that adds icon

Icon for minimize button.

This option will have no visible effect if [minimizable](#option-maximizable) option is set to `false`.

Option name:  
`icons.restore`  
  
Default value:  
`"ui-icon-newwin"`  
  
Allowed values:  
[valid jQuery icon value](//api.jqueryui.com/theming/icons/)  
any custom class name that adds icon

Icon for maximize button for when window is maximized.

This option will have no visible effect if [maximizable](#option-maximizable) option is set to `false`.

Option name:  
`maxHeight`  
  
Default value:  
`null`  
  
Allowed values:  
`null`  
integer

Max window height. Applied to both auto-sizing capabilities (when [height](#option-height) is set to `"auto"`) and [resizable](#option-resizable).

This option value is used to set CSS height, not outerHeight.

Related options:  
[height](#option-height)  
[minHeight](#option-minHeight)

Option name:  
`maximizable`  
  
Default value:  
`true`  
  
Allowed values:  
`false`  
`true`

Whether the window can be maximized by user.

This option does not affect behaviour of API method [maximize](#method-maximize).

Related options:  
[closable](#option-closable)  
[minimizable](#option-minimizable)  
[maximizedDraggable](#option-maximizedDraggable)

Related methods:  
[maximize](#method-maximize)  
[maximized](#method-maximized)  
[maximizing](#method-maximizing)

Related demo:  
[Unclosable window](../demos/technical/windowUnclosable.html)

Option name:  
`maximizedDraggable`  
  
Default value:  
`true`  
  
Allowed values:  
`false`  
`true`

Whether the window can be [dragged](#option-draggable) when it's [maximized](#method-maximize), therefore becoming [restored](#method-restore) when drag starts.

Related option:  
[maximizable](#option-maximizable)

Related demo:  
[Window "maximizedDraggable" option](../demos/functional/windowMaximizedDraggable.html)

Option name:  
`maxWidth`  
  
Default value:  
`null`  
  
Allowed values:  
`null`  
integer

Max window width. Applied to [resizable](#option-resizable).

This option value is used to set CSS width, not outerWidth.

Related options:  
[minWidth](#option-minWidth)  
[width](#option-width)

Option name:  
`minHeight`  
  
Default value:  
`150`  
  
Allowed values:  
integer

Minimal window height. Applied to both auto-sizing capabilities (when [height](#option-height) is set to `"auto"`) and [resizable](#option-resizable).

This option value is used to set CSS height, not outerHeight.

Related options:  
[height](#option-height)  
[maxHeight](#option-maxHeight)

Option name:  
`minimizable`  
  
Default value:  
`true`  
  
Allowed values:  
`false`  
`true`

Whether the window can be minimized by user.

This option does not affect behaviour of API method [minimize](#method-minimize).

Related options:  
[closable](#option-closable)  
[maximizable](#option-maximizable)

Related methods:  
[minimize](#method-minimize)  
[minimized](#method-minimized)  
[minimizing](#method-minimizing)

Related demo:  
[Unclosable window](../demos/technical/windowUnclosable.html)

Option name:  
`minWidth`  
  
Default value:  
`150`  
  
Allowed values:  
integer

Minimal window width. Applied to [resizable](#option-resizable).

This option value is used to set CSS width, not outerWidth.

Related options:  
[maxWidth](#option-maxWidth)  
[width](#option-width)

Option name:  
`modal`  
  
Default value:  
`false`  
  
Allowed values:  
`false`  
`true`

Whether the window is modal. Modal creates an overlay over all elements, optionally filtered by [modalOverlay](#option-modalOverlay) option and [modalOverlaySetsCreated](#event-modalOverlaySetsCreated) event.

Related option:  
[modalOverlay](#option-modalOverlay)

Related event:  
[modalOverlaySetsCreated](#event-modalOverlaySetsCreated)

Related method:  
[modalOverlay](#method-modalOverlay)

Related demo:  
[Modal windows](../demos/technical/windowModal.html)

Option name:  
`modalOverlay`  
  
Default value:  
`"all"`  
  
Allowed values:  
`"all"`  
`"viewport"`  
jQuery object

Specifies what elements should be covered by overlay, when modal window is [on top](#method-moveToTop). Three values are possible:

*   `"all"` means that all taskbars and windows will be covered.
*   `"viewport"` means that all windows will be covered, but not taskbars.
*   jQuery object acts as `"all"`, except elements passed in jQuery Object will not be covered by modal overlay.

Related option:  
[modal](#option-modal)

Related event:  
[modalOverlaySetsCreated](#event-modalOverlaySetsCreated)

Related method:  
[modalOverlay](#method-modalOverlay)

Related demo:  
[Modal windows](../demos/technical/windowModal.html)

Option name:  
`position`  
  
Default value:  

    {
    	my       : "center",
    	at       : "center",
    	of       : window,
    	collision: "fit",
    }

  
Allowed values:  
object with keys exactly as shown above

Specifies where the dialog should be displayed when opened. The dialog will handle collisions such that as much of the dialog is visible as possible.

The of property defaults to the window, but you can specify another element to position against. You can refer to the [jQuery UI Position utility](http://api.jqueryui.com/position/) for more details about the available properties.

Window position will be corrected if needed to fit into whatever [containment](#option-containment) has been specified.

Option name:  
`resizable`  
  
Default value:  
`true`  
  
Allowed values:  
`false`  
`true`

If set to `true`, the window will be resizable. Requires the [jQuery UI Resizable widget](http://api.jqueryui.com/resizable/) to be included, otherwise resizable functionality will be skipped, but window will be initialized.

Related events:  
[resizeStart](#event-resizeStart)  
[resize](#event-resize)  
[resizeStop](#event-resizeStop)

Option name:  
`taskbar`  
  
Default value:  
`"simone-taskbar:eq(0)"`  
  
Allowed values:  
selector  
jQuery object

Taskbar the window should be bound to.

When invalid option value is passed—selector not matching taskbar instance, or jQuery object not containing taskbar instance—there are two scenarios:

*   On window initialization, window will not be created from an element and [taskbarNotFound](#event-taskbarNotFound) event will be triggered.
*   After window initialization, when setter is used (`$( ".window" ).window( "option", "taskbar", $() );`), window will not be bound to new taskbar.

Related event:  
[taskbarNotFound](#event-taskbarNotFound)

Related method  
[taskbar](#method-taskbar)

Option name:  
`title`  
  
Default value:  
`null`  
  
Allowed values:  
`null`  
string with title

Title of the window. Title will be visible in window titlebar and on window button or in window [group](#option-group) menu.

If both [title](#option-title) and [titleLocalized](#option-titleLocalized) are not equal to `null`, the first one will be used.

Related option:  
[titleLocalized](#option-titleLocalized)

Related method:  
[title](#method-title)

Option name:  
`titleLocalized`  
  
Default value:  
`null`  
  
Allowed values:  
`null`  
string with title

Dictionary key for title of the window. Title will be visible in window titlebar and on window button or in window [group](#option-group) menu.

If both [title](#option-title) and [titleLocalized](#option-titleLocalized) are not equal to `null`, the first one will be used.

Related option:  
[titleLocalized](#option-titleLocalized)

Related method:  
[title](#method-title)

Option name:  
`widgetClass`  
  
Default value:  
`""`  
  
Allowed values:  
string

Class that gonna be added to window widget (a parent of element that `window()` method was called on).

Related method:  
[widget](#method-widget)

Option name:  
`width`  
  
Default value:  
`300`  
  
Allowed values:  
integer

Window width. It can only be set explicitly.

This option value is used to set CSS width, not outerWidth.

Related options:  
[maxWidth](#option-maxWidth)  
[minWidth](#option-minWidth)