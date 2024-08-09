The basic function of turning text or image prompts into generated AI images. For more detailed tutorials, check out our video tutorials.

Prompt: What you want to see in the image

Negative Prompt: What you don’t want in the image

Sampling Method: Your choice of sampling method theoretically won’t make a significant difference in the end result. DPM++ 2M Karras is recommended as it is on average the fastest but there is no right answer, you do you.

Width/Height: The desired size of the generated image, in pixels.

Batch Count: The number of images to be generated. It is recommended to do at least 4 to get an idea of the range of results the current prompt can yield.

CFG Scale: How closely you want the AI to follow the prompt. The standard value is 7, Increase it to follow the prompt more closely and decrease to follow it more loosely.

Seed: Set to -1 or press the die icon to generate a random image. If you want to reuse a seed form the previous image generation, in order to get similar results again, use the recycle Icon

Resizing: For img2img, the output can be resized to desired dimensions, or you can use the set square icon to have the program detect the size from the input image(s)