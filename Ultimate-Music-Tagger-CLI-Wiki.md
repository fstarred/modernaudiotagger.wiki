Ultimate Music Tagger Shell is a powerful command line music tagger.

# Ultimate Music Tagger table of contents

- [tag](#tag)
   - [single file](#tag-single-file)
     - [lastfm mode](#tag-single-file---lastfm-mode)
     - [music brainz mode](#tag-single-file---music-brainz-mode)
     - [manual mode](#tag-single-file---manual-mode)
   - [multiple files](#tag-multiple-files)
     - [lastfm mode](#tag-multiple-files---lastfm-mode)
     - [music brainz mode](#tag-multiple-files---music-brainz-mode)
     - [manual mode](#tag-multiple-files---manual-mode)
- [read](#read)
   - [read file](#read-single-file)
   - [read multiple files](#read-multiple-files)
- [rename](#rename)
   - [rename file](#rename-single-file)
   - [rename multiple files](#rename-multiple-files)
   - [rename directory](#rename-directory)
- [Linux / OS X](#linux-and-os-x)


## tag

### tag single file 

#### tag single file - lastfm mode
`umtagger.exe tag "The Beatles - Helter Skelter.mp3" -mode lastfm -title="Helter Skelter" -artist="The Beatles" -fields=ALL`

#### tag single file - music brainz mode
`umtagger.exe tag "The Beatles - Helter Skelter.mp3" -mode mbrainz -title="Helter Skelter" -artist="The Beatles" -fields=ALL -mbrainzmode=title`

#### tag single file - manual mode
`umtagger.exe tag "The Beatles - Helter Skelter.mp3" -mode manual -rartist="Release Artist" -tartist="Track Artist" -album="My Album" -year=1968 -image="The Beatles logo.png" -genres="rock, hard rock" -title="Helter Skelter" -position=1 -fields=ALL `

### tag multiple files

#### tag multiple files - lastfm mode
`umtagger.exe tag "Slipknot\*.mp3" -mode lastfm -album Slipknot -artist="Slipknot" -match=t -fields=ALL`

#### tag multiple files - music brainz mode
`umtagger.exe tag "Slipknot\*.mp3" -mode mbrainz -album Slipknot -artist="Slipknot" -match=t -fields=ALL -mbrainzmode=title` 

#### tag multiple files - manual mode
`umtagger.exe tag "Slipknot\*.mp3" -mode manual -rartist="A Artist" -tartist="Slipknot T" -album="Slipknot album"  -year=2001 -genres="metal, heavy metal" -image="D:\Images\Logo_slipknot.png" -fields=ALL`

## read

### read single file
`umtagger.exe read "The Beatles - Strawberry Fields.mp3"`

### read multiple files
`umtagger.exe read "Slipknot\*.mp3"`

## rename

### rename single file
`umtagger.exe rename "The Beatles - Helter Skelter.mp3" -pattern="%t %aa %ta %r %d %p"`

### rename multiple files
`umtagger.exe rename "Slipknot\*.mp3" -pattern="%t %aa %ta %r %d %p"`

### rename directory
`umtagger.exe rename "Slipknot Album" -ref=".\Slipknot\Spit it out.mp3" -pattern="%aa %ta %r %d"`

## Linux and OS X

Ultimate Music Tagger run under Linux or OsX with [mono](http://www.mono-project.com/download/)

To install mono and run UMT follow these simple steps:

1. Download and install mono runtime for your running OS [from this page](http://www.mono-project.com/download/)
1. Download latest Xrns2XMod release for your running OS [from this page](https://github.com/fstarred/modernaudiotagger/releases)
1. Run `mono umtagger.exe [args]`