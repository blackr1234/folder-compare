Please implement a website that meets all below requirements.
Let me know if you have any questions before doing so.

1. The website is for comparing files in 2 folders and the files inside them in the local file system of the user.
2. The user interface consists of a tab view with opened tabs at the top, where a Folders tab is always present as the leftmost tab and cannot be closed, and the rest will be the file diff tabs that can be closed.
3. Users can drag and drop folders from their local file system to the left and right panels of the Folders tab, and the website will read the file directories recursively using browser's built-in APIs once a folder is opened on any side.
4. In the Folders view, each panel has a Browse button that is always visible at the top.
5. In the Folders tab, once 2 folders are opened, it will list the folders and files in alphabetical order with folders always above files, and by default, the entire file trees will be collapsed. Users can double-click a folder row or click an arrow button next to a folder name to expand one level of the folder tree.
6. The Folders view will have these buttons: Expand All, Collapse All, Swap, Refresh, and Clear, followed by a Differences Only toggle that allows hiding same files from the Folders view.
7. In the Folders view, by default it only compares metadata. For folders, it shows red color if the file trees are different. For files, it will compare file size and last modified date but won't compare content unless the users right-click and click on the Compare option.
8. In the Folders view, users can select multiple items, which will highlight the entire rows selected by the users, when the users right-click on the highlighted items, a context menu will show up and offer a few options: Compare, Expand, Collapse, Remove from view, Copy to left, Copy to right, and Delete.
9. When users double-click a row or click on the context menu Compare option on a row, regardless of whether both sides have files, it will open up a file diff tab or switch to it if such a tab already exists.
10. In the file diff tabs, there will a few buttons: Swap, Refresh, Close, and a toggle for choosing between line/character diff highlighting. Users can also close the file diff tabs by clicking on a cross button on the tab or clicking on the mouse wheel on the tab.
11. A file diff tab will display a file only if its size is less than 5MB and contains text content. If both files can be displayed, compare their text content line by line using Myers diff, and highlight different lines in blue color.
12. The two panels that display text content in file diff tabs allow editing.
13. In a file diff tab, each side has a Save button that will be enabled only if there is a change on that file.
14. In a file diff tab, on the different lines, there will be arrow buttons between the left and right panels for copying or replacing line content from one side to another.
15. The website uses browser's page visibility API to detect when users switch to other operating system windows or browser tabs. When users come back to this website browser tab, or if users switch between tabs within this website, if the active tab is a file diff tab, it will check for file content changes, and if there are, informs users a change is detected and whether they want to refresh the tab content.
16. The website should be optimized to efficiently handle big file trees and lengthy files without causing slowness and huge memory consumption, by using virtual lists.
17. The website never uses any 3rd party library. All code must be implemented in the website source code.
18. The website will be in dark mode.
19. User select will be disabled on the entire website.

Context menu options in Folders tab:

1. Compare: Apply to all selected items. or folders, recursively compare and display white or red colors in the file tree for same or different folders and files. Note that this option won't open up a file diff tab.
2. Copy path: Copy the file or folder path to clipboard.
3. Expand: Apply to all folders in the selected items on both sides. Expand all selected folders recursively.
4. Collapse: Apply to all folders in the selected items on both sides. Collapse all selected folders recursively.
5. Remove from view: Remove the selected items from view, and next refresh won't bring them back.
6. Copy to left: Use browser API to copy the selected folders and files to the left folder. This option is disabled when users right-click on left panel.
7. Copy to right: Use browser API to copy the selected folders and files to the right folder. This option is disabled when users right-click on right panel.
8. Delete left / Delete right: Open up a confirm dialog and delete all selected folders and files on the side that users right-click on.

Other buttons:

1. Swap: Available in all tabs. It globally swaps the left and right panels on all tabs.
