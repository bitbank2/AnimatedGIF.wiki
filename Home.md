## Public API
The AnimatedGIF class exposes a few simple methods detailed below. The more challenging part of using it is when you're using a new type of media/file and/or display and need to write your own callback functions. Those are documented below the API section.<br>

This is the entire class definition for AnimatedGIF:<br>

`class AnimatedGIF`
`{`<br>
  `public:`<br>
    `int open(uint8_t *pData, int iDataSize, GIF_DRAW_CALLBACK *pfnDraw);`<br>
    `int open(char *szFilename, GIF_OPEN_CALLBACK *pfnOpen, GIF_CLOSE_CALLBACK *pfnClose, GIF_READ_CALLBACK *pfnRead, GIF_SEEK_CALLBACK *pfnSeek, GIF_DRAW_CALLBACK *pfnDraw);`<br>
    `void close();`<br>
    `void reset();`<br>
    `void begin(int iEndian);`<br>
    `int playFrame(bool bSync, int *delayMilliseconds);`<br>
    `int getCanvasWidth();`<br>
    `int getCanvasHeight();`<br>
<br>
  `private:`<br>
    `GIFIMAGE _gif;`<br>
`};`<br>

The class is basically a C++ wrapper of C code which does all of the actual work. The GIFIMAGE structure is kept private, but is passed as a pointer to the 'worker' functions. This makes it easy to lift out the C code if you want to use it in a pure C project. Here are details of each method:<br>
<br>
**open()**<br>
There are two versions of the open method - one for GIF images in memory and another for images coming from a file. Both return 1 for success, 0 for failure. The success or failure depends not just on the file successfully opening, but also on the GIF image file being parsed a little to gather the canvas size. Once this function returns successfully, you can use `getCanvasWidth()` and `getCanvasHeight()`.<br>
<br>
**close()**<br>
You can call this any time to close the file handle associated with your GIF image. For GIF files coming from memory, this has no effect.<br>
<br>
**reset()**<br>
Use this function to reset a GIF animation to the first frame in the sequence. Each frame is displayed by calling playFrame(). It returns false when it has played the last frame in the sequence. If you want to start from the first frame again without closing and re-opening the file, call reset().<br>
<br>
**begin()**<br>
Call this before using the AnimatedGIF class methods. It clears the internal variables and allows you to choose whether to provide little-endian or big-endian RGB565 colors in the palette.<br>
<br>
**playFrame()**<br>
This method decodes the current frame, updates the internal file pointer to the start of the next frame and return 1 if there are additional frames to decode or 0 if the last frame has just been decoded. You can optionally have the AnimatedGIF code manage the timing of the frames by setting bSync to true. For example, if the GIF file frameDelay is set to 100ms (10 FPS) and it takes 20ms to decode+display the frame, bSync set to true will wait for the other 80ms to pass. If you want to draw frames as fast as possible or manage the timing in your code, set bSync to false. The delayMilliseconds parameter (optional - set to NULL to ignore) will return the number of milliseconds the frame is to be displayed. Each frame can have a unique delay value.<br>
It's important to understand the each frame in a GIF animation only has to contain the changed pixels. In other words, if you want to jump forwards or backwards by N frames, you would have to re-decode the entire sequence from the start. This is why I don't offer a method to let you navigate the frames except in a forward direction, one at a time.<br>
<br>
**getCanvasWidth()**<br>
Returns the canvas width in pixels. This can be called any time after a successful open(). The canvas size determines the overall image size of an animated GIF, while each successive frame **can be any size** and only needs to be big enough to update the changed pixels for that frame.<br>
<br>
**getCanvasWidth()**<br>
Returns the canvas height in pixels.<br>
<br>
## The Callback Functions
There are 5 callback functions defined by AnimatedGIF. If you're displaying a GIF from memory, then you only need to provide a single function - GIF_DRAW_CALLBACK because the memory 'file' functions are provided for you inside the AnimatedGIF library code. The example sketches contain code which implements this sufficiently to display most GIFs properly on any LCD. Let's see what's involved in implementing it. Here's the function prototype:<br>
<br>
`typedef void (GIF_DRAW_CALLBACK)(GIFDRAW *pDraw);`<br>
<br>
The GIFDRAW structure is defined like this:<br>
<br>
`typedef struct gif_draw_tag`<br>
`{`<br>
    `int iX, iY; // Corner offset of this frame on the canvas`<br>
    `int y; // current line being drawn (0 = top line of image)`<br>
    `int iWidth; // width of the current line`<br>
    `uint8_t *pPixels; // 8-bit source pixels for this line`<br>
    `uint16_t *pPalette; // little or big-endian RGB565 palette entries`<br>
    `uint8_t ucTransparent; // transparent color`<br>
    `uint8_t ucHasTransparency; // flag indicating the transparent color is in use`<br>
    `uint8_t ucDisposalMethod; // frame disposal method`<br>
    `uint8_t ucBackground; // background color`<br>
`} GIFDRAW;`<br>
<br>
Hopefully you find the comments for each member variable pretty clear. The GIFDRAW callback is tasked with drawing the current scanline on the display. It's provided with the 8-bit pixel indexes and a palette to render those pixels as RGB565 output. It also must manage drawing (actually skipping) transparent pixels. In the example sketches you may see display library functions used which you're not accustomed to (e.g. setting the write position on the LCD). This is because working one pixel at a time on SPI LCD displays would slow the output down considerably. The only way to work efficiently on those serial displays is to write as many pixels as possible in each transaction. It also helps if your MCU can use DMA to write those pixels so that it doesn't have to wait for the each write transaction to finish. The examples which use my [bb_spi_lcd](https://github.com/bitbank2/bb_spi_lcd) library make use of DMA on a few systems. The code to manage DMA transactions hasn't been abstracted by the Arduino API, so it must be written uniquely for each MCU. Since we're trying to use as little RAM as possible on the target MCU, we need to make use of the memory built into the LCD controller. For transparent pixels, this presents a problem. We either need to have the pixels from the previous frame in our memory or "jump over" those pixels on the display. This causes quite a bit of extra delay if there are a lot of small runs of transparent pixels because switching to command mode and moving the LCD write pointer gums up the works. If you want to display frames as quickly as possible, create GIF sequences without transparent pixels.<br>
<br>
The other 4 callback functions need to be implemented if you're working with files. They implement the standard functions of open, close, read, and seek:<br>
<br>
`typedef void * (GIF_OPEN_CALLBACK)(char *szFilename, int32_t *pFileSize);`<br>
`typedef void (GIF_CLOSE_CALLBACK)(void *pHandle);`<br>
`typedef int32_t (GIF_READ_CALLBACK)(GIFFILE *pFile, uint8_t *pBuf, int32_t iLen);`<br>
`typedef int32_t (GIF_SEEK_CALLBACK)(GIFFILE *pFile, int32_t iPosition);`<br>
<br>
The challenge with the file system callbacks is that file access on Arduino is usually not associated with a simple file handle, but with a C++ class. In order to manage this in a generic way that will work for all possible systems, the AnimatedGIF class holds onto a `void *` pointer which you would like use to hold a class pointer. Let's look at the GIF_CLOSE_CALLBACK function I wrote for the Arduino SD library to understand how this is done:<br>
<br>
`void GIFCloseFile(void *pHandle)`<br>
`{`<br>
  `File *f = static_cast<File *>(pHandle);`<br>
  `if (f != NULL)`<br>
     `f->close();`<br>
`}`<br>
<br>
The trick to making it all work is just to use `static_cast` to convert the `void *` into whatever class you need to access files.<br>
<br>
See any of the sdcard example sketches for how to implement the other callback functions.<br>


