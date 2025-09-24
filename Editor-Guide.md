## Preface

### Encryption

Some savegames (mostly Ironman and Multiplayer ones) usually have a special encryption for its file contents, so that users can't easily tamper with the savegames.
This means that you can't edit most Ironman savegames and some others directly.
The lock icon and the fact that the save button is disabled indicates that a savegame is not directly editable.
However, you can make use of the [Melter functionality](https://github.com/crschnick/pdx_unlimiter/wiki/User-Guide#savegame-actions) that comes with the Pdx-Unlimiter to convert any encrypted binary savegames into normal text-based ones. (But not the other way around)
You are then able to open the melted savegame in the editor and can save the changes.

Alternatively, you can also use game functionality such as a debug mode or settings file configuration to save all files unencrypted.
How this works is heavily game dependent however.
For games like Victoria 3 this is currently the only option make encrypted saves editable as the Pdx-Unlimiter does not have an accurate melter yet for Victoria 3.
Cloud saves are especially tricky to convert to plaintext using a game specific method.
So prefer creating local campaigns rather than cloud campaigns if you intend to ever edit them.

### Achievement Eligibility

Whenever you perform an edit, the savegame checksum becomes invalid and the game disables achievements.

&emsp;

## File Structure

### File formats

A savegame can either be compressed or uncompressed, depending on the game, whether Ironman was enabled, and user settings for the game.
An uncompressed one is a simple readable text file while a compressed savegame is usually in some kind of zip file format where the contents are split into multiple files inside the zip file.
The Pdx-Unlimiter editor handles everything file format related for you so you don't have to worry about the format of your savegame at all.

When opening a savegame, the files contained in a compressed savegame are displayed like this:

![Compressed](docs/compressed.png)

If it is uncompressed, there is only one big file displayed.
The data contained in both instances is still the same, just the layout of where for example the contents of the `meta` entry are located changes.

![Uncmpressed](docs/uncompressed.png)

&emsp;

### File contents

A savegame consists out of many node entries, where each entry can have a name,
also called the key, and an associated value.
If an entry has a key name, it is formatted as `<key name> = <value>` and look like this:

![Entry](docs/data-entry.png)

If an entry does not have a key name, its index in the parent entry is displayed as its key:

![No-Key](docs/nokey.png)

&emsp;

## Navigation

The navigation bar located at the top shows you exactly
where you are currently located in your savegame and also allows you go back up by clicking on any entry in the navigation path.
It looks like this:

![Nav-Bar](docs/nav-bar.png)

You can use the arrows to go back to the last location you were at or go forward to the location you just went back from.
On the right you can also use the edit button to edit the node you are currently looking at with an external text editor.

&emsp;

### Jumps

Node jumps allow you to quickly jump to the actual definition of a data structure:
<p>
<img align="left" src="docs/jump.png" width=28/>
If this button is shown next to a node, you can click on it to jump to the node to which it refers to.
</p>
This is useful in cases where the actual data is defined somewhere else and the current entry only refers to this data definition.

Common node jump locations allow you to instantly navigate to commonly used definitions in one click by opening the `Jump to` entry in the menu bar:

![Common-Jumps](docs/common-jumps.png)

These common jump locations try to cover the most used locations so that you don't have to manually search for them.

&emsp;

## Filters

Since savegames contain thousands of node entries, it is basically required
to use filters in order to find entries that you are looking for.
The filter bar is located at the bottom and looks like this:

![Filter](docs/filter-bar.png)

The search string can be entered into the text field.
To apply a search string, you have to press **Enter**.
On the right, the **Showing results for ...** label shows the currently active filter
The various buttons on the bar have the following usages:

<p>
<img align="left" src="docs/key.png" width=35/>
A toggle button to include key names in the search.
Key names are located to the left of the equal sign of an entry.
</p>

<p>
<img align="left" src="docs/value.png" width=35/>
A toggle button to include node values in the search.
The values are the objects located to the right of the equal sign of an entry.
The value is searched recursively for the search string, so even if
the value is an object or list with many nested entries,
it matches the filter even if only one nested entry of the value matches.
Therefore, if applying your search string does not have any visible effect in narrowing your choices down,
it is recommended to turn this off and only search for key names instead.
</p>

<p>
<img align="left" src="docs/filter.png" width=28/>
Applies the filter string in the text field.
Alternatively, you can press <b>Enter</b> after typing your search string.
</p>

<p>
<img align="left" src="docs/clear.png" width=28/>
Clears the active filter.
</p>

<p>
<img align="left" src="docs/case.png" width=35/>
Toggles case-sensitive matching mode for the search string.
</p>

Note that you always have to clear the filter to display all entries of an object,
as it doesn't reset when clicking on a new list or object.
Therefore, if you used the filter to locate a certain definition, always clear the filter afterwards.

&emsp;

## Data Types

To the right of the `=` sign, you can find the value of each node entry:

![Values](docs/data-entry.png)

The value can be one of many different types:

#### Primitives

The associated values can be of one of the following primitive types:
<p>
<img align="left" src="docs/boolean.png" width=28/>
Boolean, either <i>yes</i> or <i>no</i>
</p>
<p>
<img align="left" src="docs/integer.png" width=28/>
Integer, e.g. <i>124</i>
</p>
<p>
<img align="left" src="docs/float.png" width=28/>
Floating point number, e.g. <i>1.12</i>
</p>
<p>
<img align="left" src="docs/text.png" width=28/>
Text, e.g. <i>"Text value"</i>
</p>
<p>
<img align="left" src="docs/game-value.png" width=28/>
A game specific value, e.g. the relgion id <i>catholic</i> in eu4.
While it looks like a normal Text value, the difference is
that you can basically assign anything to a text value while
you can only assign certain things to a game specific value without breaking the game
</p>
<p>
<img align="left" src="docs/color.png" width=28/>
Color
</p>

&emsp;

#### Lists

A value can also be a list of any of the primitive types of the ones listed above and would look like this:

![List-Entry](docs/list-entry.png)

You can expand the list contents by clicking on it.
For any list, you can also use a preview feature to peek at its contents:
<p>
<img align="left" src="docs/preview.png" width=28/>
A button that you can hover over to get a preview of the list contents in text form.
</p>

&emsp;

#### Objects

If entries of a list also have key names associated with them, they can be thought of as objects.
A special type descriptor is then used to distinguish them from normal lists:
<p>
<img align="left" src="docs/complex.png" width=28/>
Complex type, assigned if a list contains key-value pairs on its own, its type is described as complex
</p>

&emsp;

#### Synthetic lists

It is also possible that in the underlying data, there are multiple consecutive entries with the same key name.
In this case, they are automatically merged into a synthetic list entry, to improve readability:

![Synthetic-Entry](docs/synthetic.png)

They are called synthetic, because these entries do not actually exist like this in the savegame.
In the case shown above, there actually exist 819 entries with the key `rebel_faction` instead.
Synthetic entries can not be edited directly with an external editor, only its child nodes can.

&emsp;

### Node tags

Node tags provide a graphical preview or other information for some nodes, for example CK3 coat of arms.
If a node is tagged, the following buttons can be shown:
<p>
<img align="left" src="docs/preview_tag.png" width=28/>
Indicates that a graphical preview is available.
</p>
<p>
<img align="left" src="docs/info_tag.png" width=28/>
Indicates that useful information can be shown for a node.
</p>

A CK3 coat of arms preview window looks like this:

![Coat-Of-Arms](docs/coa.png)

&emsp;
&emsp;
&emsp;

## Complex edits

If you want to do more than just changing a simple value, you will have to use the external text editor integration of the editor. You can edit the contents via the edit button in the top-right corner:

![Nav-Bar](docs/nav-bar.png)

This will open the entire node in a text editor. You can configure the editor it uses in the editor settings menu. Once you save your changes made in the text editor, the Pdx-Unlimiter will register the change and apply your changes to the data structure.

### Modifying nodes

Any changes will be parsed and applied to the node. This can even include data type changes, so make sure you know what you're doing. The editor will validate that the syntax is correct, but not whether the actual contents make sense for the game. 

### Deleting nodes

If you want to delete a whole node, just deleting all the contents in the text editor isn't going to work. Instead, to delete the node, you have to navigate to the parent node in the navigation bar, and click edit on this node. Then remove the single node from the parent and save.

### Synthetic nodes

Nodes of the synthetic data type cannot be edited directly as they don't exist as shown in the save itself. Instead, you can use the same approach as deleting nodes where you navigate to the parent node in the navigation bar first and edit that one instead. 
