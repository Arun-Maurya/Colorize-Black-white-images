<div class="cell markdown" id="ONf1qRd1K7J7">

# Colorize Black white Image

This Deep Learning Project aims to provide colorizing black & white
images with Python.

In image colorization, we take a black and white image as input and
produce a colored image. We will solve this project with OpenCV deep
neural network.

</div>

<div class="cell markdown" id="pasjVk5WRXMM">

<img src="Animation.gif" />

</div>

<div class="cell markdown" id="Tb-GeIj8Nl6Y">

### Lab Color Space:

Like RGB, Lab is another color space. It is also three channel color
space like RGB where the channels are:

    L channel: This channel represents the Lightness
    a channel: This channel represents green-red
    b channel: This channel represents blue-yellow

In this color space, the grayscale part of the image is only encoded in
L channel. Therefore Lab color space is more favorable for our project.

In this deep learning project, we will use OpenCV DNN architecture which
is trained on ImageNet dataset. The neural net is trained with the L
channel of images as input data and a,b channels as target data.
