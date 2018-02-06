# SDExplorer Wiki
**SDExplorer** (Sequence Diagram Explorer) is a flexible and lightweight tool for visualizing program's behavior. We take `traces` as input and draw Sequence Diagrams. We focus on the mission "Exploring large sequence diagrams and digging out the useful information".

- [Project Homepage](https://lyukx.github.io/SDExplorer/)
- [Github Repository](https://github.com/Lyukx/SDExplorer)

## Requirement
Please import [d3.js](https://d3js.org/) while using **SDExplorer**.

A guaranteed version of d3.js is `3.5.6`. You can simply import it using cdn:
```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/d3/3.5.6/d3.min.js"></script>
```

## Installation
 - Download `sd.js` or `sd.min.js`.
 - Import it like this:
 ``` html
 <script src="{{ js directory }}/sd.js"></script>
<!-- Or use a minimized file to speed up loading -->
 <script src="{{ js directory }}/sd.min.js"></script>
 ```