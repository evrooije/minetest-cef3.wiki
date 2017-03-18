### Source Files
API can be found (and must be included) in mt_cef.h.

```
#include "mt_cef.h"
```
The implementation is in mt_cef.cpp.

### MinetestBrowser
The MinetestBrowser is a singleton wrapping CEF3 and providing a way to manage WebPages. Basic usage is (for now):

```
MinetestBrowser::Initialize();
WebPage* webPage = MinetestBrowser::GetInstance()->CreateWebPage(
    "mybrowser", Environment->getVideoDriver(), browsertexture,
    geom.X, geom.Y, url
);

bool exit = false;
while (!exit) {
    MinetestBrowser::Update();
    exit = doOtherGameLoopStuffUntilExit();
}

webPage->Close();
MinetestBrowser::Shutdown();
```

#### static void Initialize();
Initialize the browser API. This must be called before anything else. Internally it sets up the CefSettings and calls CefInitialize to start the Chrome sub-processes, all ready to be used to render web pages.

#### static MinetestBrowser* GetInstance();
Gets the singleton instance of the browser API.

#### static void Shutdown();
Shuts down the MinetestBrowser, internally calls CefShutdown to stop the Chrome sub-processed.

#### static void Update();
Update CEF, so that data is fetched and the internal browsers call render handlers to draw to the target buffer.

#### WebPage* CreateWebPage(std::string name, video::IVideoDriver *driver, video::ITexture *texture, int width, int height);
Create an empty web page of given size. The name specified can be used to retrieve the WebPage later from the MinetestBrowser singleton.

#### WebPage* CreateWebPage(std::string name, video::IVideoDriver *driver, video::ITexture *texture, int width, int height, std::string url);
Create an empty web page of given size and open the URL. Warning, the URL is not parsed yet for correctness.  The name specified can be used to retrieve the WebPage later from the MinetestBrowser singleton.

### WebPage
A WebPage is what one can consider to be a tab in a web browser, showing a single page. Internally it sets up a render handler (MinetestCefRenderHandler) and then passes this to a CEF client (MinetestCefClient). The MinetestCefClient does not do a lot except holding the render handler. The MinetestCefRenderHandler is the class (implementing CefRenderHandler) that does all the hard work. Basically it copies the CEF buffer into an Irrlicht texture buffer, like so:

```
void MinetestCefRenderHandler::OnPaint(CefRefPtr<CefBrowser> browser,
                                       PaintElementType type,
                                       const RectList &dirtyRects,
                                       const void *buffer, int width,
                                       int height)
{
	irr::u8* data = (irr::u8*) m_texture->lock();
	memcpy(data, buffer, width*height*4);
	m_texture->unlock();
}
```
This is all there is to it to render web pages to the Irrlicht texture! And, of course, a shared library of 60+ MB uncompressed.....

In case you keep a reference in your own code to the web page make sure you clear it after use. When not keeping a reference, the MinetestBrowser singleton can be used to retrieve the WebPage by name to do resizes, loading new URLs or closing the web page.

#### void Open(std::string url);
Open the URL. Is called when calling the MinetestBrowser::CreateWebPage method with a URL. The URL is currently not checked for correctness.

#### void Close();
Must be called to close web pages and clean up the resources.

#### void SetSize(int width, int height);
Not implemented yet, but must be called to resize the browser e.g. when resizing the Minetest main window.
