<h2>Overview</h2>

This expert provides the ability to search external sources for help on editor identifiers when the IDE cannot provide any context information.

![](https://github.com/DGH2112/DGH-IDE-Help-Helper/blob/Features/HelpInEditView/Images/DGHIDEHelpHelper.gif)

I wrote this because it would seem that the later IDEs (XE7 as an example) no longer contain the Win32/64 MS help they used to therefore pressing F1 in the editor for help on say <code>FileCopyEx</code> will not get you very far. This expert in this instance will check whether the IDE can provide help for this context word and if not, allow you to search external internet sources like Google or MSDN automatically (you can configure these - see below).

I will be writing a blog post on how this works (from an OTA point of view) as a new article on the Open Tools API so you can all understand what I've done.

<h2>Browser Interface</h2>

This browser is built from a minimalist point of view to save screen space.

On the left of the address / URL bar are the Back and Forward buttons. On the right are the Stop, Refresh, Open (open in an external browser) and Config buttons.

You can type a new URL into the address bar and press enter and it will be displayed and you can type a word and press enter to get a default (IE) search for the word.

<h2>Configuration</h2>

This configuration dialogue can be invoked from the gear toolbar icon at the far right of the browser toolbar.

![](https://github.com/DGH2112/DGH-IDE-Help-Helper/blob/Features/HelpInEditView/Images/DGHIDEHelpHelperConfig.gif)

The dialogue allows you to configure/reconfigure Search URLs. Each Search URL MUST have a %s within it at the location where the identifier word from the editor needs to be inserted for a valid search.

Also, you can add Permanent URLs that will always be available from the drop-down URL list in the browser.
