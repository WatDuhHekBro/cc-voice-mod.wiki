Welcome to the cc-voice-mod wiki!

# Efficient Audacity Instructions
## Audacity
- Drag your main track in that you want to split up.
- Make a selection of each part you want to extract.
- CTRL + ALT + I
- Remove the whitespace from the beginning to the track. Preferrably from the start of the track to the 0 position. This is instead of dragging the track backwards because you'd have to switch tools and you can actually move tracks before 0, which isn't useful in this case. Alternatively, in preferences under import/export, check "ignore blank space at the beginning".
- Then for each track, rename it to its langUid.
- Once you're done, Export Multiple (CTRL + SHIFT + L), select the .ogg format, split files based on tracks, name files using label/track name (because you already did the numbering), then export.
- Also, you can't remove metadata automatically from Audacity. So just check "Don't show this when exporting audio".

## Removing Metadata
*If you're ok with having messy metadata tags, then you're all set.*
- Open up Mp3tag, then browse to the location where you saved your .ogg files, select all (CTRL + A).
- Remove Title and Track in all selected files by changing those from <keep> to <blank>. Then save (upper left corner).
- Note that it's probably better to keep certain tags in there such as Author.