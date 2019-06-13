# Fauxbar Changelog

### 14 June 2019 – v1.8.1

- Fixed a database locking issue that was introduced in Chrome 75.
- Slightly increased Address Box result padding.
- Added info when prompting to add an Address Box result keyword.
- Updated suggested keyboard shortcuts.

---

### 23 May 2019 – v1.8.0

Added trimming options under Options > General > Input Boxes:
- Trim pasted text, and
- Trim search queries.

Since [Google deprecated Chrome Apps back in 2017](https://blog.chromium.org/2016/08/from-chrome-apps-to-web.html):
- The option to show App Tiles is now off by default.
- The option to show Apps on Fauxbar's menu bar is now off by default.

Other fixes and improvements:
- Updated keyboard shortcut instructions.
- Added <kbd>keyboard styling</kbd> around certain keyboard shortcut examples.
- Fixed a potential window-closing issue.
- Fixed an issue where Address Box results would display `Error: URI malformed`.
- Fixed a search query POST encoding issue (with thanks to [Warren Bank](https://github.com/warren-bank)).
- Fixed an error that could occur on webpages that did not have a `<title>` set.
- Fixed Address Box results' Right-click > Edit Bookmark context menu links being outdated.
- Fixed an issue where Site Tiles without a URL would cause an error.
- Fixed Chrome icons in Fauxbar's menu bar being outdated.

---

### 16 January 2018 – v1.7.4

- Improved AJAX performance.

---

### 29 December 2017 – v1.7.3

- Fixed an Address Box issue where quotes in URLs could make Fauxbar hang.
- Removed Fauxbar's "Delete from history" and "Quick Delete" features due to an issue with Chromium's History API not deleting URLs.

---

### 6 December 2017 – v1.7.2

- Fixed an issue where the search engine table wasn't getting updated with the new encoding column.

---

### 5 December 2017 – v1.7.1

- Added encoding options beside each search engine to choose how to handle space characters.
- Added an option to not record errors.
- Google's "I'm Feeling Lucky" fallback Address Box behaviour has been removed for new installations; a regular search is now performed instead.
- Updated the security policy to allow `http` and `https` images to be loaded as Fauxbar's background image.
- Updated Bing and Yahoo! search engines to use https.
- Tidied the menubar.
- Fixed an issue where URL keywords weren't getting deleted if a keyworded URL was removed from the user's history or bookmarks.
- Fixed an issue where certain apps wouldn't launch.
- Fixed an issue when clicking the "Edit Tiles" button from the Options page.

---

### 19 April 2017 – v1.7.0

 - Added the ability to open all bookmarks from a folder.
 - Fixed an issue where certain app types wouldn't launch.

---

### 5 February 2017 – v1.6.1

- Fixed a keyword issue.

---

### 16 January 2017 – v1.6.0

- Added new option: "Highlight matching words":
 - Available under Options > Address Box > Results.
 - Colors can be changed under Colors & Styling.
- macOS: Improved readability:
 - Increased padding on elements.
 - macOS' menu font is now used.
- Fixed an issue where clicking "Reindex..." under Options > Management would not show the indexing progress screen.
- Fixed an issue where the Options' close button was not positioning properly.

---

### 10 April 2016 – v1.5.0

- Added [DuckDuckGo](https://duckduckgo.com/) as a default search engine.
- Updated Search Box favicons for Bing, Google, and Yahoo!.
- Updated the default page icon in the Address Box to match Chrome's default Omnibox icon.
- Increased padding on the Address Box and Search Box.
- Increased padding on Address Box results.
- Removed the option and functionality for "Show speech input options" because x-webkit-speech has been deprecated and no longer works.
- Replaced Google Code links with GitHub links in the Fauxbar menubar menu.
- Removed Facebook and Twitter links.
- Removed the Donate button. (though if you'd like to throw a couple of dollars my way, please purchase a copy of [my game](https://www.tallowmere.com/) and have some fun!)
- Removed the Support section from the Options page. (the links to the GitHub [Issues](https://github.com/ChrisNZL/Fauxbar/issues) page from the Fauxbar menu is good enough)
- Removed instructions to email error logs from the error log viewer. Please submit issues to the [Issue Tracker](https://github.com/ChrisNZL/Fauxbar/issues) if needed.
- The Options page now refreshes itself if you change to a different tab and then switch back, in an effort to resolve an issue where images within the Options page become hidden for some reason I can't figure out.
- Fixed an error occurring when attempting to create a notification when indexing was complete.
- Fixed the Options page throwing an error.
- Fixed an error occurring when clicking a number field on the Options page.
- Fixed an issue where using a search engine in the Address Box would increase the Address Box's padding.
- Fixed site tile titles that were too long sometimes not wrapping and increasing the tile's height.
- Fixed Address Box and Search Box icons sometimes being hidden when returning back to an open Fauxbar tab.

---

### Previous versions

For previous versions dating back to 2011, please view [Fauxbar's Google Code Changelog archive](https://code.google.com/archive/p/fauxbar/wikis/Changelog.wiki).