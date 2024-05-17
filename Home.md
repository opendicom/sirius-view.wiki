sirius-view
===========

sirius-view is an html5 dicom viewer.

html5 means that the client of a webpacs requests to view a study, the pacs responds to the client with the code of sirius-view and a **listOfSeries** to be represented. This listing then appears in the client browser as a left column with clickable icons. The user select one of them to view the corresponding series.

## listOfSeries

The listOfSeries is a fairly simple json doc obtained as a response to the request:

`https://pacsweb/study/listOfSeries?Euid=studyiuid`

json response:
```
[
   {
      "icon":"data:image/png;base64,sbG8sIFdvcmxkIQ==",
      "number":"1",      
      "desc":"Topogram",      
      "time":"14:05:03",
      "url":"https://pacsweb/series/dckv?studyiuid-seriesuid",
   },
   ...
]
```

## series/dckv

When invoked, the url of a series returns all the necessary attributes of all the instances of the series in a http body response with simple format:

```
uint8 keybytes uint32 valbytes ... 0x00000000
```

uint... is the length of what follows. In the case of keybytes, uint8 count is of 8-byte-words. In the case of valbytes, uint32 count is of 2-byte-words.

A key uint8 == 0x00 indicates the end of the body

Los keys tienen el formato definido en [studydckv](https://github.com/jacquesfauquex/DCKV/wiki/studydckv)