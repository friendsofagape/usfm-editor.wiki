# USFM Editor MVP High-Level Design

_Prepared by Albeit Technology LLC, for unfoldingWord_

This document describes the software changes needed to improve the [USFM Editor component](https://github.com/friendsofagape/usfm-editor) from its current (0.6.0) release to _minimum viable product_ (MVP). In the MVP, the component will meet the requirements for use in its flagship consumer, the [Autographa](https://autographa.org/) Bible translation application.

***

# MVP Phase 1 (0.7)

_Released as [0.7.0-SNAPSHOT.1](https://github.com/friendsofagape/usfm-editor/releases/tag/0.7.0-SNAPSHOT.1)_

## ✔️ Component design

The basic editor component will support only programmatic (API) commands for applying tags and chapter-verse structure. High level components will add GUI elements such as the toolbar and pagination. Exact implementation is to be determined by the implementor, but [higher-order components](https://reactjs.org/docs/higher-order-components.html) are a promising approach here.

## ✔️ Styling

The component should provide a mechanism such as CSS to allow overrides of its default visual styling. Using plain CSS with careful class definitions instead of [Material-UI](https://material-ui.com/) allows more fine-grained control to the application.

## ✔️ Read-only mode

The component should be usable in a read-only snippet mode to display (not edit) scripture fragments.

## ✔️ Book headers

The editor should allow programmatic access to the [identification headers](https://ubsicap.github.io/usfm/identification) of a document (though these will not be displayed or editable by the user through this component).

Book [major title (\mt)](https://ubsicap.github.io/usfm/titles_headings/index.html#mt) tags should be partially supported. Multiple levels and lines need not be supported. WYSIWYG editing is not required.

## ✔️ Joined verses

The editor should not allow the user to reorder verses or specify lettered sub-verses, but must allow joined verses (that is, verse ranges).

##### ✔️ Join
To create a verse range, the user may select an existing verse number (or a verse range) marker and choose &quot;join with previous verse&quot;, and the editor will concatenate their contents and replace the verse number with a verse range (or expand the range if it is already a range).

##### ✔️ Unjoin
User may click on an existing verse range marker and choose &quot;unjoin verses&quot; and the editor will split out the individual verses as their own nodes. The contents will not be redistributed among the verses but will remain in the first of the split verses.

## ✔️ Verse add/remove

##### ✔️ Programmatic API
An API will be available to specify the chapter/verse structure of the document. The editor will add or remove chapters and verses from the document as needed to match the requested structure. New verses will be added after any existing text content, and the preexisting content of any removed verses will be concatenated into the previous verse.

##### ✔️ GUI
The user interface should allow for adding and removing chapters and verses at the end of the document. The interface for this will be consistent with the joined verses UX, appearing as a context menu on the number markers.

The GUI for this feature must be disableable programmatically, as it will not be used for Autographa.

## ✔️ Automated testing

An automated test suite should be created for component testing.

##### ✔️ Testing approach
The frameworks, libraries, and approaches [recommended by React](https://reactjs.org/docs/testing.html) are preferred. Prefer small, fast component tests in the spirit of unit testing.

##### ✔️ Test cases
Test cases should be created for the following purposes:

- Test error-prone features
- Demonstrate that text is preserved in input/output
- Demonstrate that tags, including unsupported tags, are preserved in input/output, but not necessarily stable in structure

***

# MVP Phase 2 (0.8)

## ✔️ Navigation

### ✔️ Whole-book USFM
The editor should not depend on the application to split USFM documents into chapters. The editor API should deal in whole book USFM documents.

### ✔️ Chapter selection
##### ✔️ Chapter paging
A pagination component will wrap the basic editor and present only one chapter at a time for editing. Selection of the active chapter should be allowed programmatically.
##### ✔️ GUI
A GUI is also required for chapter selection, and will fire commands at the chapter paging component. This selector will typically be shown above the editor, like another toolbar. However, this selector UI must be programmatically hideable for use in applications (such as Autographa) which provide their own chapter selection UI.

### ✔️ Verse navigation events
To allow for syncing with other application panels, the editor must publish _cursor-entered-verse_ events and accept _go-to-verse-number_ commands.

## ✔️ Toolbar

A toolbar fixed at the top of the screen will be added to support user commands. Text formatting buttons (currently in a hovering context menu) will appear here. The toolbar will fire commands to the basic editor component.

The styling commands available on the toolbar should be separate from other implementation details, such as in a separate file of toolbutton definitions. Each toolbutton definition record should specify the icon, text, and action(s) to call on the basic editor.

## ✔️ Fixed size and content scrolling

Since the component is expected to be displayed at a fixed size in applications such as Autographa, the document panel should scroll scripture content within the editor. This capability should be implemented as a higher-level component, rather than by the basic editor.

## ✔️ Text selection

To prevent large formatting mistakes, selection of scripture text will be constrained from crossing verse boundaries.

## ✔️ Developer support

#### ✔️ Documentation

Usage documentation should be expanded to include per-component Styleguidist pages or similar.

#### ✔️ Code style

Code style rules should be specified in a configuration file for ESLint or similar. Consider adding a linter to the commit checks on GitHub Actions.



# ❌ ~~MVP Phase 3 (0.9)~~

_Plans are changing, stay tuned...._

## ❌ Footnotes and cross references

[Footnotes](https://ubsicap.github.io/usfm/notes_basic/fnotes.html) and [cross references](https://ubsicap.github.io/usfm/notes_basic/xrefs.html) (collectively called &quot;notes&quot; here) must be supported. Tool buttons will create these elements. If scripture text is selected at the time of creation, the quoted text should be added to the new \fq or \xq tag within the new note. When a note is inserted, or when its &quot;caller&quot; character is subsequently clicked, a note editor box will be brought into focus (either by scrolling to the element, or, preferably, causing it to peek into view) to edit the note contents.

The following tags must be supported while in the note editor:

1. Footnote origin reference (\fr)
2. Footnote text (\ft)
3. Footnote translation quotation (\fq)
4. Footnote alternate translation (\fqa..\fqa\*)
5. Cross ref origin reference (\xo)
6. Cross ref text (\xt)
7. Cross ref quotation (\xq)

## ❌ New USFM tags

The list of supported formatting tags will be expanded to include the following [poetry](https://ubsicap.github.io/usfm/poetry) and [special text](https://ubsicap.github.io/usfm/characters/index.html#special-text) styles:

1. Poetry line (\q#)
2. Paragraph (\p)
3. Name of Deity (\nd ..\nd\*)
4. Words of Jesus (\wj .. \wj\*)

## ❌ Extensibility

Character format tags should be defined in an extensible way so new tags can be added without modifying editor logic. The table will likely be implemented as JSON containing USFM tag id, HTML rendering, CSS rules, and possibly special implementation functions for each tag.

## ❌ Versions and compatibility

At time of release, the editor should be current with the following:

#### ❌ Slate
The [Slate library](https://www.npmjs.com/package/slate) should be updated to the current version in the Slate v0.50+ (a.k.a. 0.5x) architecture. The architecture is not expected to change from 0.50+ soon, but if and when that happens, [migrating](https://docs.slatejs.org/concepts/xx-migrating) will be a significant task and is beyond the scope of this work.

#### ❌ Browsers

The editor should function under current versions of Chrome, Safari, and Firefox.
