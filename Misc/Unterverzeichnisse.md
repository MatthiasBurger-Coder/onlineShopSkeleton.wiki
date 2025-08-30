# Creating subdirectories (folders) in this wiki

Here is how to create subpages inside folders — either directly in the GitHub UI or via Git on your machine.

Important concept:
- GitHub Wiki does not create “real” filesystem subdirectories in the classic sense for navigation. Instead, you define a virtual structure by naming pages with slashes and linking to them (e.g., [[Section/Subpage]]). The wiki UI and sidebar will reflect this structure symmetrically.
- URLs are slugified: spaces usually become hyphens in the page URL. For example, a page titled "Feature/The first Feature/The first Feature" can appear as /wiki/Feature-The-first-Feature-The-first-Feature in the browser URL. Both link styles can be supported by providing pages with matching paths/titles.

## 1) In the GitHub UI
- Go to the Wiki and click "New Page".
- Use a title with a slash to define the folder structure, e.g.: `Guides/Setup` or `Section/Subpage`.
- GitHub will automatically create a folder (e.g. `Guides`) and the page `Setup` inside it.
- You can link to such pages with `[[Guides/Setup]]`.

Notes:
- The page URL also reflects the folder structure, e.g. `/wiki/Guides/Setup`.
- To simulate a landing page within a section, you can create `Guides/Index` and link to it from within your section.

## 2) Via Git (locally in the .wiki repository)
- Clone or open this `.wiki` repository locally.
- Create folders and files as usual, for example:
  - Folder: `Guides`
  - File: `Guides\Setup.md`
- Commit and push your changes. The wiki will then display the subpages accordingly.
- Linking works the same way: `[[Guides/Setup]]` (or classic Markdown link: `[Setup](Guides/Setup)`; the `.md` extension is not needed for the wiki link).

## 3) Improve navigation (optional)
- Create a `_Sidebar.md` to display a persistent navigation, for example:
  - `- [[Home]]`
  - `- [[Guides/Setup]]`
  - `- [[Section/Subpage]]`
- You can use indentation to represent a visual hierarchy in the sidebar.

## Summary
- Create subpages/folders using a "title with slash": `Section/Subpage`.
- Locally via Git: create folders + `.md` files and push.
- Links: `[[Section/Subpage]]` or `[Text](Section/Subpage)`.
 
Go back to [[Home]]