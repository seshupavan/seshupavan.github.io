---
title: Community Computer Vision Course
date: 2023-12-05
---

I co-wrote all ten lessons of [Unit 1, Fundamentals of Computer Vision](https://huggingface.co/learn/computer-vision-course/en/unit1/chapter1/motivation), for Hugging Face’s Community Computer Vision Course.

We start with something most of us can do without giving it much thought. Someone kicks a ball towards you and you kick it back. By the time your foot meets the ball, you’ve already figured out where it is, how fast it’s moving and where you need to be to kick it.

Now try writing a rule to help a computer find the ball. “Look for something round” sounds reasonable until you realise you’ve included soap bubbles and left out rugby balls. That’s where we introduce the idea of teaching a computer by showing it examples.

## What’s in a picture?

We spend a fair bit of the unit on what happens inside a camera, from the light hitting the sensor to the numbers we store for each pixel.

Take a photo of a kitten running across a room. If the camera collects light for too long, the kitten moves quite a distance during the exposure. You end up with a perfectly sharp sofa and a blurry kitten. Later, when we cover filters, that photo gives us a reason to ask how much of the missing detail we can recover by sharpening it.

One of the sections I wrote compares [images, video, audio and tabular data](https://huggingface.co/learn/computer-vision-course/en/unit1/image_and_imaging/image#difference-between-image-and-video). Here’s a small example you can play with.

<figure class="frames">
<figcaption>Read the frames from left to right.</figcaption>
<div class="sequence" aria-hidden="true"><span></span><span></span><span></span></div>
<label><input type="checkbox"> Reverse the frame order</label>
<p aria-live="polite">The ball moves <span class="forward">from the far court to the near court</span><span class="reverse">from the near court to the far court</span>.</p>
</figure>

Keep an eye on the middle frame as you reverse the order. You can give exactly the same answer to “Where’s the ball?” both times. Your answer to “Which way is it going?” changes.

## Finding the same spot twice

Towards the end of the unit, we ask readers to [match points in two photos using OpenCV](https://huggingface.co/learn/computer-vision-course/en/unit1/feature-extraction/feature-matching).

Imagine taking two photos of the court from slightly different angles. Pick a small patch of green in one and try finding it in the other. You’ve got a much better chance if your patch includes the corner where two white lines meet.

In the exercise, we use an algorithm called SIFT to describe the patterns around interesting points in each photo. For each point, we look for the two closest matches in the other photo. If both look almost equally good, we skip that point. Think of those identical stretches of white line halfway along the court.

## Writing the unit together

When I opened [our first pull request](https://github.com/huggingface/computer-vision-course/pull/73), I had to explain why it was so long. We’d assumed it would be easier for the Hugging Face team to review a chapter in one go. They wanted to see where we were going while we were still writing. I told them I’d send smaller drafts more often.

[Meet the course team](https://huggingface.co/learn/computer-vision-course/en/unit0/welcome/welcome#meet-our-team)
