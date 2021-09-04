Dill2 v20201220

    Included a parser for the content of the #content# area. You can now use Markdown to easier get stuff done.
    New versioning system. Instead of using a number, the release date of when a release was built, is now being used for the version number.

Dill2 v3.0.1

    Added new option to select FTP mode (active, passive). Passive mode is set by default for new website projects. For existing projects, please create a new field of type SQLITE3_INTEGER in the table website_project_settings, called ftps_mode_passive.

Dill2 v3.0.0

    Added adjustable font-size to the editor.
    Added progression bar for generating and uploading websites.
    Added PHP support.
    Only generate what has changed (Sync).
    Only upload what has changed (Sync).
    FTPS is no longer supported as it requires PHP7 support (wxPHP is not compatible with PHP7).
    Improved UI
    Lots of other bugfixes.

Dill2 v2.1.2

    Cleaned up directory.
    Added shortcut as an alternative to "bin/dill2.wxphp".

Dill2 v2.1.0

    Uploading via SFTP or FTPS now works (BETA).
    Website project settings have been rewritten completely. Tables in the website project database have been modified accordingly.
    Uploading now is more transparent because of the added generic progress bar.

Dill2 v2.0.2

    The generation of md5 checksums now won't break the uploading process anymore.
    Creating a backup now simply involves copying the source directory to a target directory. The creation of .tar.gz backups has been removed, because of many issues regarding the Phar PHP library.
    Two warning messages have been resolved, and thus, won't appear no more. Those warning messages were about the removal and creation of files during the generation process of a website project.

Dill2 v2.0.1

    Fixed an error where the IDs' of the main- and subnavigations would be assigned to the a tag instead of the li tag.

Dill2 v2.0.0

    It is now possible for the user to use private and public ssh keys to upload a website project to a webserver without having to use a username and password again. A checkbox has been added aswell. If keys and the checkbox have been set, a website project can be uploaded by a single click.
    The Media heading has been renamed to Pictures.
    Upon selection of an image in the top-right listbox (Pictures), the entire relative path to the image is copied to the clipboard.
    A small image preview has been added aswell (below the Picures section) which shows the image of the current selection.
    Icons have been created.
    The ID CSS property has been added to the main menu elements, so that users may be able to customize them to their needs.

Dill2 v1.9.0

    Dill2 now starts maximized
    Added horizontal scrollbars to the Templates,CSS files, JavaScript files, Media and Download listboxes. They will only be shown if the name of an item is longer than what can be displayed.
    The links in the main and sub nav can now be highlightend if the current visited pages is the same as the link. The CSS class to do so is called active_link.

Dill2 v1.8.0

    Changed the code to upload the website: Dill2 v1.8.0 now supports syncing the entire website. This means that one won't have to deleted files and directories manually. Adding files and creating directories still works as usual. This update is quite a big step in my opinion! Enjoy!

Dill2 v1.7.1

    Pressing CTRL+S no longer marks a file as being edited.
    Pressing the backspace key now also marks the file as being edited.

Dill2 v1.7

    Added wrapping of long lines support.
    Added auto-indentation support (4 spaces is the default auto-indentation, can't be changed)
