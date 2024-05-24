# dckvHTTPapi

## listOfSeries

The listOfSeries is a fairly simple json doc obtained as a response to the request:

`https://pacsweb/study/listOfSeries?Euid=studyiuid`

Euid: Exam uid. We prefer the term exam to the term study, because the first letter E is different from S (which is the first letter of Series).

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
(uint8 keybytes uint32 valbytes)* 0x00
```

uint... is the length of what follows. In the case of keybytes, uint8 count is of 8-byte-words. In the case of valbytes, uint32 count is of 2-byte-words.

A key uint8 == 0x00 indicates the end of the body. This is the last byte of the response.

Keys format is defined in [studydckv](https://github.com/jacquesfauquex/DCKV/wiki/studydckv)