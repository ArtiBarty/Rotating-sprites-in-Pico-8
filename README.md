# Rotating-sprites-in-Pico-8
Demo on how to rotate sprites in Pico 8

## Basic
This method uses sin and cos to plot each pixel from the sprite sheet directly onto the screen. 

This method is quick and simple but misses spots at certain rotations, causing gaps to appear in the final rotated sprite.

A good starting place for figuring out rotation maths: 1.6: Applying Trigonometric Functions to Angles of Rotation - [Mathematics LibreTexts](https://math.libretexts.org/Courses/Rio_Hondo/Math_175%3A_Plane_Trigonometry/01%3A_Right_Triangles_and_an_Introduction_to_Trigonometry/1.06%3A_Applying_Trigonometric_Functions_to_Angles_of_Rotation)

## Backwards
This method uses the same logic as the initial method but in reverse. It rotates the area it gets pixels from on the spritesheet, then places them in a square on the screen. 

This method is very quick and doesn't miss any spots on the final sprite but borrows pixels from neighbouring sprites in the spritesheet. These would need to be filtered out with a mask.

This method is inspired by Fred72's rspr found at: [Rotating a sprite around its center](https://www.lexaloffle.com/bbs/?tid=3593). (Fred72's version is more performant and features a mask for neighbouring pixels)

## 2 Passes
This method uses the same logic as the initial method but effectively makes a second pass of each pixel by incrementing by half pixels - opposed to whole pixels - each iteration. 

This method fills in any missed spots from the original image but costs twice as much as the initial method.

## 3 Shear Method
This method is an adaptation of Alan Paeth's "Fast algorithm for general raster rotation" from 1986.  As the name suggests, the method uses 3 shears to rotate the image. The shear operations are done in the order: x shear, y shear, and another x shear. This rotates the image, but only accurately to 90 degrees, where you must flip the image for another 90 degrees of rotation. This method is usually used by just moving around pixels already drawn to the screen; however, in my implementation, I have applied the shear rotation before drawing the sprite to the screen each frame.

This method is fast and draws directly to the screen, but the result can appear chaotic and distorted in some cases.

Here's the original paper by Alan W. Paeth from 1986: [pp077-081-Paeth-1986.pdf](https://www.computerrobotvision.org/vi-archives-1982-to-1996/VI1986/pp077-081-Paeth-1986.pdf)

Here's a video of it in action: [Rotating a sprite in ATARI BASIC](https://www.youtube.com/watch?v=RtiIqzbwxkc)


Bear in mind the implementation of these methods does not represent final products and can 100% be optimised further. 
I hope this helps anyone looking to write their own sprite rotation scripts in Pico-8!
