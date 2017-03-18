Very simple, for now only FormSpec. The minimal mod can be found in games/browser_test/mods. I copied the bones (hence the texture on the node) and on_punch I open the browser. This spec seems to give a nice wide view browser UI, albeit with very thick borders:

```
size[14,10] browser[1,1;12,8;https://www.youtube.com/embed/diubaOKUzLs?autoplay=1]
```

The "browser" element obviously creates a browser (WebPage class internally). Make sure to not set the size to 0,0 as this will most definitely crash as I have not yet implemented a guard for this condition...