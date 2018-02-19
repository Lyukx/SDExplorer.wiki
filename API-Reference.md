SDExplorer has a `SDViewer` class for basic features.

To Generate a new `SDViewer` class:
```javascript
var graph = new sd.SDViewer(objects, groups, messages, draw_area_id);
```
`draw_area_id` is a html label to hold sequence diagram (see https://github.com/Lyukx/SDExplorer/wiki/Quick-Start).

API of `SDViewer`:
```javascript
compress()
decompress()
getContext()
resume()
locate(messageId, scaleX, scaleY)
```