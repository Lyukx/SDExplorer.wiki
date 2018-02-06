We prepare a [playground](https://lyukx.github.io/SDExplorer/playground.html) to show the basic behavior of SDExplorer. 

## Usage
 - Write traces in the left part.
 - Press `Generate` button to generate a sequence diagram.
 - Press `Compress` button to compress/decompress the diagram using loop summarization.

## Trace syntax
To simplify the input of traces, we designed a simple language.

A message(trace) can be written in the form:
```
FROM_WHOM -> TO_WHOM :: MESSAGE_CONTENTS
```
To describe a `return` message, simply use `return` and the top message of call stack will be returned (If the messages are not returned, return messages will be automatically added at the end):
```
return
```

A group can be written in the form:
```
GROUP_NAME :: OBJECT_1, OBJECT_2, OBJECT_3, ...
```
There are 2 limitations that:

 - Group information should be placed **after** message information
 - The first message is regarded as message from `main thread`, and multi-thread is not yet supported in this playground