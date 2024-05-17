sirius-view
===========

sirius-view is an html5 dicom viewer.

html5 means that the client of a webpacs requests to view a study, the pacs responds to the client with the code of sirius-view and a manifest listing the series to be showned. This listing appears in the client browser as a left column with clickable icons. The user select one of them to start viewing the study and con click any other icon to see the other series.

The icon manifest is a fairly simple json doc obtained as a response to the request:

`https://pacsweb/study/serieslist?studyiuid`

response:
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

When invoked, the url of a series returns all the necesary attributes of all the instances of the series in a html body response with simple format:

```
uint32 keybytes uint32 valbytes ...
```

uint32 is the length of what follows. A key uint32 == 0 indicates the end of the body