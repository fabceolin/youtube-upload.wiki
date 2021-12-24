```
# using xonsh
# The order-filtered.txt file contains on file per line, without quots
for l in map(str.strip, open('order-filtered.txt')): 
   ~/googledrive/youtube-upload/youtube-upload --playlist="Playlist" --title @(l) @(l) | tee uploaded.txt 
```