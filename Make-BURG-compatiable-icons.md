
information taken directly from this page:
https://code.google.com/p/burg/wiki/ThemeCustomization

    The size of large icon is 128 x 128. BURG only support RGB png, you need to convert it if it uses indexed color or greyscale.

    The size of small icon is 24 x 24, you can generate it by scaling down the large icon.

    The size of grey icon is 128 x 128, here is the process to generate it from large icon using GIMP:

    Open the large icon in GIMP.
    Click menu "Image->Mode->Greyscale", this convert it to black and white image.
    Click menu "Image->Mode->RGB". BURG don't support greyscale format, so you need to change the mode back to RGB.
    Click menu "Image->Scale Image...", scale the image size to 90 x 90.
    Click menu "Image->Canvas Size...". In "Canvas Size" part, set width and height to 128. In "Offset" part, click "Center". Then click "Resize" at the bottom.
    Click menu "File->Save as". In the dialog about PNG plug-in can't handle layer offsets, size or opacity, use "Export". 
