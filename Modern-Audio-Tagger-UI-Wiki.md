# Modern Audio Tagger Wiki page

## Table of Contents

1. [Database search](#Database-search)
1. [Automatic tag](#Automatic-tag)
1. [Manual tag](#Manual-tag)
1. [Rename file](#Rename-file)
1. [Batch helper](#Batch-helper)

### Database search

![database_search](https://github.com/fstarred/modernaudiotagger/blob/master/docs/assets/batch_s.jpg?raw=true)

Retrieve songs information from [http://www.last.fm/](lastfm) or [http://musicbrainz.org/](musicbrainz) sites. It is also possible to do a direct search with the mbid value (ex. "_c879b2d8-20da-4b6c-bbdd-c933aa1bef3c_" in the "album" field will find Wasting Light of Foo Fighters

### Automatic tag

![Automatic tag](https://github.com/fstarred/modernaudiotagger/blob/master/docs/assets/tag_auto_s.jpg)

Tag files using the tracks retrieved from internet database content.
Besides the standard tag action by item's order, it is also possible to tag files by matching an item's field with filename.
There are two kind of matching:

**Tag by matching name**

![Search by name](https://github.com/fstarred/modernaudiotagger/blob/master/docs/assets/tag_by_name.png?raw=true)

Tag file using match track _name_ <<>> _filename_

For example, "_Thriller.mp3_" will matches item "_Thriller_" instead of "_Human nature_"

**Tag by matching position**

![Tag by position](https://github.com/fstarred/modernaudiotagger/blob/master/docs/assets/tag_by_position.png?raw=true)

Tag file using match track _position_ <<>> _filename_

For example, "_Beat it_" is the track #07 of the album _Thriller_. MAT will attemp to tag a filename that matches something like "_Track 7.mp3_" or "_Track 07.mp3_" or "_07 Track.mp3_"

### Manual tag

![Manual tag](https://github.com/fstarred/modernaudiotagger/blob/master/docs/assets/tag_manual_s.jpg?raw=true)

Manually tag the selected files with the input set by the user on the tag panel.
Unchecked fields will be ignored.

### Rename file

![Rename file](https://github.com/fstarred/modernaudiotagger/blob/master/docs/assets/rename_s.jpg?raw=true)

Rename all selected files or the working folder using a specific pattern.
There is also a list of all available patterns.
For example, pattern "_%p - %t_" will rename the file with _"position - title"__.mp3_

### Batch helper

![Batch helper](https://github.com/fstarred/modernaudiotagger/blob/master/docs/assets/batch_s.jpg?raw=true)

Modern Audio Tagger is bundled with the relative application shell called UMTaggerShell.exe which is into the installation folder.