# Downloads


This page is intended to become a downloads page.

For the moment, it contains just a few Windows builds. I cross-compiled them using MinGW on linux,
they start fine under wine, and I've heard they run fine on a real copy of Windows as well.

They were compiled with support for both the `sqlite3` and the `leveldb` backends. The redis backend
was not compiled in.

The packages also include the manual, both in `rst` format (readable like plain text), and HTML format

## Installation
* Download the appropriate version.

> [minetestmapper (20150301 - 32-bit)](downloads/windows/minetestmapper-20150301-win32.zip)

> [minetestmapper (20150301 - 64-bit)](downloads/windows/minetestmapper-20150301-win64.zip)

* (optional) Verify the integrity of the file. There are several MD5 and SHA1/SHA256 checksum
  calculators out there.
  [Microsoft](http://support.microsoft.com/kb/841290) has an (unofficial) version as well.

        minetestmapper-20150301-win32.zip:
        MD5: ac339a74783cfe7460af29d36e077b90
        SHA1: 3c3a57597fdbfceaf87d4970d3adecb5fc077c41
        SHA256: 1915cb690f17de7435371f8f06a9480d6eb100f3b3be41079644f5539adfe8e1

        minetestmapper-20150301-win64.zip:
        MD5: 444f792f44be2ed6ae1c50f93056256e
        SHA1: ddbc7f45c6403745d348221cdad8c3357e10a217
        SHA256: 0adff28966199e957515e43f4d4bc229c36a3383e38acce30b179f8e454c6f45

* Unpack it somewhere in your user directory. Do not place it in `c:\Program Files\`
  or another 'standard' location for programs. That seems to cause problems. Alongside your minetest
  package should be just fine.
* Start minetestmapper from a command-line.

        minetestmapper-20150301\bin\minetestmapper.exe

If all is well, it prints a long help message. Next, read the manual (included in the `doc` directory),
and start mapping.

