#### Screenshot management with automated sorted.
#### So since ShareX is not supported on MacOS, here's my somewhat neat attempt with a shell script and the build in "Automator".


# Run the following commands.

Create the folders
```zsh
mkdir ~/Screenshots && mkdir ~/Screenshots/_unsorted
```
Change the default location for screenshots
```zsh
defaults write com.apple.screencapture location /Users/spodai/screenshots/_unsorted; killall SystemUIServer
```
Create the script
```zsh
nano ~/sort_screenshots.sh
```
Copy the script
```zsh
#!/bin/zsh

# Define paths
SOURCE_DIR="/Users/spodai/screenshots/_unsorted"
DEST_BASE="/Users/spodai/screenshots"

# Loop through images in the unsorted folder
for file in "$SOURCE_DIR"/*.(png|jpg|jpeg); do
    # Skip if no files found
    [[ -e "$file" ]] || continue

    # Get the creation month and year (Format: 2026-01)
    # Using 'stat' to get modification time on macOS
    FOLDER_NAME=$(stat -f "%Sm" -t "%Y-%m" "$file")

    # Create the destination folder if it doesn't exist
    mkdir -p "$DEST_BASE/$FOLDER_NAME"

    # Move the file
    mv "$file" "$DEST_BASE/$FOLDER_NAME/"
done
```
Make it executable
```zsh
chmod +x ~/sort_screenshots.sh
```

# Automator
1. Open **Automator**.
2. Select **New Document** -> **Folder Action**.
3. At the top, choose: "Folder Action receives files and folders added to: **_unsorted**".
4. Search for the action **Run Shell Script** and drag it into the window.
5. In the script box, simply put: `~/sort_screenshots.sh`.
6. Save it as "SortScreenshots".
