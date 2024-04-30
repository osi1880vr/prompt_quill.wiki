![image](https://github.com/osi1880vr/prompt_quill/assets/87379616/e2c1f682-8ddd-42d0-a52a-73c425b82d7b)

The Chat Tab (I may rename that sometime)
Here you can manually explore your prompts and create fantastic prompts out of a few simple words.
Just put your prompt into the input field at the bottom and submit, after a short time (depending on your GPU or CPU) you will get your output.

You can use the _Translate_ Checkbox if you like to enter your input in your native language, it will then get translated by a google service into english. 
With the checkbox _Batch_ you get multiple prompts generated, one for your initial prompt and one for each entry we fetched from the vector store. Usually we take 5 results from the vector data, so for each of this 5 we then run the process as if that entry was a input and generate a prompt from there again fetching 5 results from the vector store each time.

With the checkbox _Summary_ you enable to create a summary of the generated prompt. Sometimes this is a little shorter and nicer formated. It will for sure give a different image. If it is better or not is up to you to decide. Prompt Quill is about exploration and not an exact science.

What it also does is, if it finds negative prompt information in the stored prompt data it will also give you this information, for some of the prompts it will also tell which model from civitai might be a good match for your kind of prompt.

As an example here I go with:

a nice cat

it then produces this output

_A charming illustration of a well-groomed cat wearing an Issey Miyake-designed outfit, sitting in a cozy living room setting. The cat, with its expressive eyes and sweet smile, gazes at the viewer with an air of contentment. The room is bathed in soft, warm lighting, casting gentle shadows on the walls and furniture. The artwork is rendered in high-definition, with intricate details and vibrant colors, evoking a sense of comfort and tranquility._

_Maybe helpful negative prompt:_

_out of frame, lowres, text, error, cropped, worst quality, low quality, jpeg artifacts, ugly, duplicate, morbid, mutilated, out of frame, extra fingers, mutated hands, poorly drawn hands, poorly drawn face, mutation, deformed, blurry, dehydrated, bad anatomy, bad proportions, extra limbs, cloned face, disfigured, gross proportions, malformed limbs, missing arms, missing legs, extra arms, extra legs, fused fingers, too many fingers, long neck, username, watermark, signature_

