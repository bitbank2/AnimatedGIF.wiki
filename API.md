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
