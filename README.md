New version of my music player for starfall, garry's mod
Connect the chip to a screen and check below

Commands:
!play url or FILE:path/to/file.mp3 - plays song directly (file path relative to game, add "sound/" to the start of the path, after FILE: of course)
!addList url or path/to/file.txt - adds songs from list into library (file path relative to data/sf_filedata/)
!play (alone) - unpauses song if one is playing
!pause - toggles pause
!volume - change volume (whole numbers, i.e 100 for 100% volume, supports higher than that tho)

Navigation:
while looking at screen
arrow up/down - move selection up and down
enter - open selected artist tab/play selected song
backspace - return to previous menu


Playlist format:
"URL/FILE:path/to/file.mp3"||"Artist - Name"

Music player 4/5 format is also supported but not required anymore (first line having --@name ..., the player checks if the playlist's first entry is --, if not, start reading from there)
