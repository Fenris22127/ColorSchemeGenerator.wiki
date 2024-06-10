# Output
The PDF file created by the program can be downloaded manually or automatically once the process finishes. If the file is downloaded automatically, it will be saved in the Downloads folder.

## Pages Overview
<img src="https://github.com/Fenris22127/ColorSchemeGenerator/assets/114744247/86e58f04-8d05-44f0-9145-915e7c3af024" alt="Overview over page 1" width="500">
<img src="https://github.com/Fenris22127/ColorSchemeGenerator/assets/114744247/a0e43b38-55c9-4508-b6c3-748fb1c3f731" alt="Overview over page 2" width="500"> <br>

<p>Page 1 shows the file name right below the header. Right next to the selected image (or below, depending on the image size), the chosen number of main colours are listed. Their colour values are specified in hexadecimal format, as an HSB triplet and as an RGB triplet. Below the colours are the colour scheme averages, listing the average colour (more precisely, the average hue), the average saturation and the average brightness. Note, that this table might be on page 2 if the image is in landscape format.</p>
<p>Page 2 shows the extracted main colours on a colour wheel. Additionally, the selected image's meta-data is listed. Pages 3 and 4 list the selected colour harmonics for the main colours.</p>

<img src="https://github.com/Fenris22127/ColorSchemeGenerator/assets/114744247/14176a91-e754-4c54-b003-c3d1a6917390" alt="Overview over page 3" width="500">
<img src="https://github.com/Fenris22127/ColorSchemeGenerator/assets/114744247/16e0a2d6-68f4-4790-9fce-85563292e15b" alt="Overview over page 4" width="500">

## Meta Data
**1 — File name**

The file name and extension of the chosen image as displayed in the file explorer.

**2 — Image**

The image chosen by the user that is used to generate the colour scheme.

**3 — Colour Scheme**

The colour scheme generated from the image along with the colour codes in HEX, RGB and HSB.

**4 — Colour Wheel**

Shows the main colours of the colour scheme in a colour wheel.

**5 — Averages of colour scheme**

Shows the average colour, whether the colours are saturated or unsaturated on average along the average saturation and 
whether the colours are bright or dark on average along the average brightness.

**6 — Metadata of image**

Shows the metadata of the image, if available.

**6.1 — File name**

The display name of the file, which is also displayed in the file explorer. The file title set in the details tab of 
the file properties may differ.

**6.2 — File type**

Shows you the file type of your file. This is either a "JPG"/"JPEG" (no difference) or a "PNG" since the program only 
accepts files of that type.

**6.3 — File size**

Shows the file size in the appropriate unit, meaning it is within the 1 - 999.99 range of the unit, except for MB, 
which is in the 0–999.99 range.

**6.4 — Creation date**

Shows the date and time of the creation of the file according to the time zone of the user.

**6.5 — Last modified**

Shows the date and time of the last modification of the file according to the time zone of the user. This includes 
modifications that change the files' metadata, such as editing the name, owner or permissions.

**6.6 — Last accessed**

Shows the date and time of the last time the file has been accessed, meaning it has been opened. This can mean the file 
was opened by the user or a program.

**6.7 — Height**

Shows the height of the image in pixels. This value might change according to the rotation of the image.

**6.8 — Width**

Shows the width of the image in pixels. This value might change according to the rotation of the image.

**6.9 — Colour Space**

A colour space is a range of colours on a spectrum that can be displayed visually.

<picture>
    <source srcset="https://github.com/Fenris22127/ColorSchemeGenerator/assets/114744247/740b4fbf-95b4-485c-80d6-5573a4982557"  media="(prefers-color-scheme: dark)">
    <img src="https://github.com/Fenris22127/ColorSchemeGenerator/assets/114744247/44fa19c7-6887-4962-9c54-a3983bc90320" alt="The RGB color space visualised" width="300">
</picture><br>
<i>Example of the visualization of the RGB color space</i> <br>

R stands for red, G stands for green and B stands for blue. When the image supports transparency, the A stands for 
alpha (transparency value). <br>
These colours have to be stored in a format readable to a computer. Usually, color spaces are 8-bit large, which can be imagined as 8 boxes holding a single colour value. <br>

<img src="https://github.com/Fenris22127/ColorSchemeGenerator/assets/114744247/61de2a92-56f2-4754-8575-a180f0ec4355" alt="An image of 8 boxes" width="600"> <br>

3 bits store red, 3 bits store green and 2 bits store blue, since the human eye is less sensitive to blue light. <br>

<img src="https://github.com/Fenris22127/ColorSchemeGenerator/assets/114744247/65262b6d-e671-4ea9-bc8f-897cf3d105dd" alt="An image of 8 boxes, 3 are red, 3 are green and 2 are blue" width="600"> <br>

If the image supports transparency, each colour only gets two bits and the alpha value is stored in the 7th and 8th boxes. 
Usually, the colour space name will contain an A somewhere, like in RGBA. <br>

<img src="https://github.com/Fenris22127/ColorSchemeGenerator/assets/114744247/76378007-d4dd-4f00-8235-364d1ad27751" alt="An image of 8 boxes, 2 are red, 2 are green, 2 are blue and 2 are white" width="600"> <br>

The boxes holding the colors can be moved around to create different colour spaces like the BGR colour space. This only means that the order of the boxes holding the colours is reversed. <br>

**6.10 — Colour components**

Shows the number of colour components of the image. This includes red, green and blue, making for three colour components. If the image supports transparency, the alpha channel is counted as the fourth colour component.

**6.11 — Bit depth**

This shows the number of bits used to indicate the colour of a pixel. The higher the bit depth, the more bits (boxes) are used to store the colour. With more bits, gradual changes in colour can be displayed more accurately. 
Bit depth is most notable when working with gradients as gradients will start showing clear steps in colour as the bit depth goes down. <br>

<picture>
    <source srcset="https://github.com/Fenris22127/ColorSchemeGenerator/assets/114744247/2174020c-0f68-43a9-b416-302e3f652e5c" media="(prefers-color-scheme: dark)">
    <img src="https://github.com/Fenris22127/ColorSchemeGenerator/assets/114744247/358567a9-b1c3-4953-a638-658f18a05576" alt="A visualisation of bit depth with gradients" width="400">
</picture><br>

**6.12 — Transparency**

Shows, how the image supports transparency. If the image does not support transparency, this will be displayed 
as "completely opaque". If transparency is supported, the image is either completely transparent or allows gradual 
steps in transparency (value between 0 and 1). <br>

**6.13 — Alpha**

Shows, whether the image supports transparency. If the image does not support transparency, this will be displayed as "Transparency not supported by colour model". If transparency is supported, this will be displayed as "Transparency supported by colour model". <br>

**6.14 — Alpha type**

Shows whether the alpha is premultiplied.
This can easily be explained by this quick example,
where we want to add a tree (image 1) to an image of a landscape (image 2).

 <img src="https://github.com/Fenris22127/ColorSchemeGenerator/assets/114744247/40571b0d-2781-4ce8-bf5c-a790878208d7" alt="A picture of a tree in front of a grey background" width="200">
 <img src="https://github.com/Fenris22127/ColorSchemeGenerator/assets/114744247/2ca6a282-9ffb-4464-985b-0a914ac2b860" alt="A picture of a landscape" width="200">

Now, the background of the image with the tree is not transparent, so if we were to add that image onto image 2, it would cover image 2 completely.
To fix this, we need to create an alpha mask. The alpha value controls the transparency of an area, so an alpha mask specifies which areas should remain opaque and which ones should be transparent. Transparent areas are usually shown as black in the mask, while opaque areas are white.
These masks are applied to the image by multiplying the mask with the image.

<picture>
    <source srcset="https://github.com/Fenris22127/ColorSchemeGenerator/assets/114744247/24ddd3f0-a8fc-4c84-bdd0-352688b296f2"  media="(prefers-color-scheme: dark)">
    <img src="https://github.com/Fenris22127/ColorSchemeGenerator/assets/114744247/e1df09ad-9a05-4daa-aafd-74f7eb159669" alt="A visualisation of how to create an alpha mask for image 1" width="600">
</picture><br>

Then, we need to cut out space for the tree on the new background by using the same, but inverted mask. Now everything but the area of the tree is white, meaning only the space, where the tree will be added is transparent.

<picture>
    <source srcset="https://github.com/Fenris22127/ColorSchemeGenerator/assets/114744247/e111138e-b1f7-461b-b42b-712400d72e6d"  media="(prefers-color-scheme: dark)">
    <img src="https://github.com/Fenris22127/ColorSchemeGenerator/assets/114744247/8223cede-a57b-4ee6-8e0b-a4ebeef10e92" alt="A visualisation of using the created alpha mask on image 2" width="600">
</picture><br>
Finally, we can add the masked first image into the masked second image, where it will fill the transparent area.

<picture>
    <source srcset="https://github.com/Fenris22127/ColorSchemeGenerator/assets/114744247/3be54237-c2f7-40c5-8060-876e1a5ee806"  media="(prefers-color-scheme: dark)">
    <img src="https://github.com/Fenris22127/ColorSchemeGenerator/assets/114744247/bfca6a42-3fd1-411f-9177-35f6fdf95fc4" alt="A visualisation of adding image 1 to the masked image 2" width="600">
</picture><br>

For the first two steps, I used a multiplication symbol to show the mask being applied.
This is because masking means multiplied.
Therefore, premultiplied is pre-masked.
An image with premultiplied alpha already has information about the individual image components.
This could look like this:

<picture>
    <source srcset="https://github.com/Fenris22127/ColorSchemeGenerator/assets/114744247/d4896677-ec43-4b13-b67c-a35b2760f608"  media="(prefers-color-scheme: dark)">
    <img src="https://github.com/Fenris22127/ColorSchemeGenerator/assets/114744247/cebb83ef-3de9-44c8-a95e-8696e72fff9a" alt="A visualisation of adding each layer of the combined images" width="800">
</picture>
