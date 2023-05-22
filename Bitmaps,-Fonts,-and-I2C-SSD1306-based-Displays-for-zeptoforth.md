# Synopsis

zeptoforth 0.49.0 (and later) includes optional support for bitmaps, monospace bitmap fonts, and I2C SSD1306-based displays. It also includes a simple ASCII monospace bitmap font. These enable displaying graphics and text on I2C SSD1306-based displays. The source files mentioned below are to be loaded by the user after specifying either `compile-to-flash` or `compile-to-ram` (which is the default).

These are implemented as follows:

* Bitmaps are implemented as the `<bitmap>` class, in the `bitmap` module, in `extra/common/bitmap.fs`.
* Monospace bitmap fonts are implemented as the `<font>` class, in the `font` module, in `extra/common/font.fs`. These are dependent upon the `<bitmap>` class and thus `extra/common/bitmap.fs`.
* I2C SSD1306-based displays are implemented as the `<ssd1306>` class, in the `ssd1306` module, in `extra/common/ssd1306.fs`. These inherit from the `<bitmap>` class, and thus are dependent upon `extra/common/bitmap.fs`.
* A simple 7x8 ASCII monospace bitmap font is implemented as `a-simple-font`, in the `simple-font` module, in `extra/common/simple_font.fs`. `a-simple-font` is an instance of the `<font>` class and thus is dependent upon `extra/common/font.fs` and `extra/common/bitmap.fs`.

It should be noted that everything below is specifically *not* multitasking-safe. One must protect all of the above with a lock or otherwise ensure single access (e.g. by having a single task which manages bitmaps, fonts, and displays).

All operations that can be done on bitmaps are also valid on I2C SSD1306-based displays; unless specific for the latter, we will refer solely to bitmaps from here on.

Note that operations on displays update their *dirty rectangle* to ensure that when displays are updated, a minimal rectangle of pixels will be transmitted to the display transparently. While methods pertaining to dirty states exist for non-display bitmaps, they are merely placeholders to be overridden in displays.

Bitmaps have a coordinate system where (0, 0) is in the upper left-hand corner of the bitmap. In the below operations, the provided column/row pairs are on the upper left-hand corner of the areas of both destination and source bitmaps.

Drawing words defined for bitmaps, in the `<bitmap>` class, are as follows:

* Modifying a pixel in a bitmap with a constant value. This is implemented by the word `draw-pixel-const` with the signature ( *constant* *column* *row* *op* *dst-bitmap* -- ).
* Modifying a rectangle in a bitmap with a constant value. This is implemented by the word `draw-rect-const` with the signature ( *constant* *column* *column-count* *row* *row-count* *op* *dst-bitmap* -- ).
* Modifying a rectangle in a bitmap with a rectangle from another bitmap. This is implemented by the word `draw-rect` with the signature ( *src-column* *dst-column* *column-count* *src-row* *dst-row* *row-count* *op* *src-bitmap* *dst-bitmap* )
* Getting the state of a pixel in a bitmap. This is implemented as the word `pixel@` with the signature ( *column* *row* *bitmap* -- *state* ). Note that here *state* is either `true` or `false` depending on whether the pixel is set or unset, respectively.

In each of these cases, *op* may be one of:

* `op-set`, for setting pixels
* `op-or`, for oring pixels
* `op-and`, for anding pixels
* `op-bic`, for bit clearing pixels
* `op-xor`, for exclusive oring pixels

The operations defined for fonts, in the `<font>` class, are as follows:

* Modifying a bitmap with a character from a font. This is implemented by the word `draw-char` with the signature ( *char-index* *column* *row* *op* *dst-bitmap* *font* -- ). Note that *char-index* need not be between 0 and 255.
* Modifying a bitmap with a string from a font as a horizontal line of characters. This is implemented by the word `draw-string` with the signature ( *char-addr* *char-count* *column* *row* *op* *dst-bitmap* *font* -- ). Note that currently this does not support Unicode; for printing characters outside the range 0 to 255 use `draw-char` mentioned above.

Here *op* has the same meaning as with `<bitmap>` methods.

In the case of `draw-pixel-const` and `draw-rect-const`, mentioned above, the constant value used is a byte, where the byte used is treated as being eight discrete pixel values for rows from the top of the bitmap modulo eight. For zero constants for all pixels to which they are applied, use `$00`; for one constants for all pixels to which they are applied, use `$FF`.

Displays have an `update-display` word with the signature ( *display* -- ), in the case of the I2C SSD1306-based display in the `<ssd1306>` class, that transmits all the pixels within the display's dirty rectangle in the display's buffer to the display and then clears the display's dirty rectangle. This word must be called to display changes made to a display. Note that it is useful to carry out multiple drawing operations grouped together before calling `update-display` not just for performance's sake but also so that the results of the drawing operations are displayed together at once.

I2C SSD1306-based displays also have a word `display-contrast` in the `<ssd1306>` class with the signature ( *contrast* *display* -- ) that takes a contrast value from `$00` to `$FF` and a display. Note that a contrast value `$00` may turn off the display. The default contrast value is `$01`.

# Initialization

`<bitmap>` instances are initialized with `init-object` (in the `oo` module) as ( *buffer-addr* *column-count* *row-count* `<bitmap>` *object-addr* -- ). *buffer-addr* here is an address of an area of memory of at least the size in bytes returned by `bitmap-buf-size` (in the `bitmap` module), which has the signature ( *column-count* *row-count* -- *bytes* ). *column-count* and *row-count* here are the number of columns and rows in the bitmap. *object-addr* here is the address of the memory where the `<bitmap>` instance will be initialized.

`<font>` instances are initialized with `init-object` as ( *buffer-addr* *default-char-index* *char-column-count* *char-row-count* *min-char-index* *max-char-index* `<font>` *object-addr* -- ). *buffer-addr* here is an address of an area of memory of at least the size in bytes returned by `font-buf-size` (in the `font` module), which has the signature ( *char-column-count* *char-row-count* *min-char-index* *max-char-index* -- *bytes* ). *default-char-index* here is the default character index to use when a character index is lower than *min-char-index* or greater than *max-char-index*; it must be within this range, inclusive. *char-column-count* and *row-column-count* here are the number of columns and rows in each character in the font. *min-char-index* and *max-char-index* here are the minimum and maximum character indices, inclusive, defined in the font; all other characters will be replaced by *default-char-index*. *object-addr* here is the address of the memory where the `<font>` instance will be initialized.

`<ssd1306>` instances are initialized with `init-object` as ( *pin0* *pin1* *buffer-addr* *column-count* *row-count* *i2c-addr* *i2c-device* `<ssd1306>` *object-addr* -- ). *pin0* and *pin1* here are GPIO pins matching the I2C peripheral *i2c-device* which are to be initialized for use with said I2C peripheral. *buffer-addr* here is an address of an area of memory of at least the size in bytes returned by `bitmap-buf-size` (mentioned above). *column-count* and *row-count* here are the number of columns and rows in the display, typically 128 and either 64 or 32 respectively; these must match the values provided to `bitmap-buf-size`. *i2c-addr* here is the 7-bit I2C address of the display; typically this is `SSD1306_I2C_ADDR`, i.e. `$3C`, as defined in the `ssd1306` module. *object-addr* here is the address of memory where the `<ssd1306>` instance will be initialized.

`a-simple-font` is initialized with `init-simple-font` in the `simple-font` module. Calling this is necessary before using `a-simple-font`.

# Examples

## Hello, World!

Here we initialize an I2C SSD1306-based display of size 128x64 pixels tied to GPIO pins 14 and 15 of the RP2040 (pins 19 and 20 on the Raspberry Pi Pico) corresponding to I2C peripheral 1 with a buffer whose size is calculated with `bitmap-buf-size`. Then we draw "Hello, World!" centered in the middle of the display with `draw-string` with the operation `op-set`. Afterwards, we exclusive-or the rectangle from (32, 0) to (96, 64) with `$FF` with `draw-rect-const` with the operation `op-xor` and then update the display.

    oo import
    bitmap import
    ssd1306 import
    font import
    simple-font import
    
    128 constant my-width
    64 constant my-height
    
    my-width my-height bitmap-buf-size constant my-buf-size
    my-buf-size 4 align buffer: my-buf
    <ssd1306> class-size buffer: my-ssd1306
    14 15 my-buf my-width my-height SSD1306_I2C_ADDR 1 <ssd1306> my-ssd1306 init-object
    
    init-simple-font
    
    s" Hello, World!" my-width 2 / 7 13 * 2 / - my-height 2 / 8 2 / - op-set my-ssd1306 a-simple-font draw-string
    $FF my-width 4 / my-width 2 / 0 my-height op-xor my-ssd1306 draw-rect-const
    my-ssd1306 update-display

## Draw random sprites onto the display

Here we initialize an I2C SSD1306-based display like before. We then initialize a bitmap `my-sprite` with a 4x4 buffer whose size is calculated with `bitmap-buf-size`, drawing a small circle in it with `draw-rect-const` with the operation `op-set`. Then we exclusive-or the contents of the display with this bitmap at random coordinates with `draw-rect` with the operation `op-xor` 256 times, each time updating the display and waiting 50 milliseconds before drawing again.

    oo import
    bitmap import
    ssd1306 import
    rng import
    
    128 constant my-width
    64 constant my-height
    
    4 constant my-sprite-width
    4 constant my-sprite-height
    
    my-width my-height bitmap-buf-size constant my-buf-size
    my-buf-size 4 align buffer: my-buf
    <ssd1306> class-size buffer: my-ssd1306
    14 15 my-buf my-width my-height SSD1306_I2C_ADDR 1 <ssd1306> my-ssd1306 init-object
    
    my-sprite-width my-sprite-height bitmap-buf-size constant my-sprite-buf-size
    my-sprite-buf-size 4 align buffer: my-sprite-buf
    <bitmap> class-size buffer: my-sprite
    my-sprite-buf my-sprite-width my-sprite-height <bitmap> my-sprite init-object
    $FF 1 2 0 1 op-set my-sprite draw-rect-const
    $FF 0 4 1 2 op-set my-sprite draw-rect-const
    $FF 1 2 3 1 op-set my-sprite draw-rect-const
    
    : test
      256 0 ?do
        random my-width my-sprite-width - umod { sprite-col }
        random my-height my-sprite-height - umod { sprite-row }
        0 sprite-col my-sprite-width 0 sprite-row my-sprite-height op-xor my-sprite my-ssd1306 draw-rect
        my-ssd1306 update-display
        50 ms
      loop
    ;

Afterwards, execute:

    test  ok

## Drawing a character onto a bitmap and reading its pixels

Here we create a bitmap of size 7x8 and set it with a single character at (0, 0) with `draw-string` with the operation `op-set`. Then we use `pixel@` to read each pixel that had been written to the bitmap and print it out to the console, showing the character which had been written to the bitmap.

    oo import
    bitmap import
    font import
    simple-font import
    
    7 constant width
    8 constant height
    
    width height bitmap-buf-size buffer: my-buf
    <bitmap> class-size buffer: my-bitmap
    my-buf width height <bitmap> my-bitmap init-object
    
    : test
      init-simple-font
      s" @" 0 0 op-set my-bitmap a-simple-font draw-string
      height 0 ?do
        cr
        width 0 ?do
          i j my-bitmap pixel@ if ." #" else ." ." then
        loop
      loop
    ;

Afterwards, execute:

    test 
    .####..
    #....#.
    #.####.
    #.#..#.
    #.###..
    #......
    .####..
    ....... ok