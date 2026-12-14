# Editor Themes (How to install) 🎨

1.  **Clone the Repository**

    Open your terminal and clone this repository.

    ```bash
    git clone [https://github.com/](https://github.com/)[your-username]/[your-repo-name].git
    ```

2.  **Copy the Theme File**

    Copy the `.xccolortheme` file to Xcode's theme directory.

    ```bash
    # First, create the directory if it doesn't exist
    mkdir -p ~/Library/Developer/Xcode/UserData/FontAndColorThemes/

    # Now, copy the theme file
    cp "[Your Theme Name].xccolortheme" ~/Library/Developer/Xcode/UserData/FontAndColorThemes/
    ```

    On Xcode 27 or later, also copy the matching `.xcworkspacecolortheme` file when there is one (quit Xcode first). Xcode 27 uses it instead of the `.xccolortheme`.

    ```bash
    cp "[Your Theme Name].xcworkspacecolortheme" ~/Library/Developer/Xcode/UserData/FontAndColorThemes/
    ```

## Applying the Theme in Xcode 🚀

1.  **Restart Xcode** to ensure it loads the new theme.
2.  Open Xcode's settings by navigating to **Xcode > Settings...** (or **Preferences...** on older versions).
3.  Go to the **Themes** tab.
4.  Select **[Your Theme Name]** from the list on the left.

That's it! Enjoy your custom theme across all your machines.

## Zed (Everforest with a black editor) 🌲

`zed/everforest-black.json` matches the EverforestDark Xcode theme: Everforest Dark Hard with a pure black editor, a darker interface around it, and the terminal scrollbar hidden.

1.  Install the **Everforest** extension (command palette → `zed: extensions`).
2.  Open your settings (command palette → `zed: open settings file`).
3.  Merge the keys from `zed/everforest-black.json` into it. If you already have a `terminal` block, add only its `scrollbar` entry.
