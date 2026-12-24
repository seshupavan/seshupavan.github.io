---
title: Community Computer Vision Course
date: 2023-12-05
---

A tennis ball is just above the net. Is it coming towards you or moving away?

I worked on questions like this with the team behind the first unit of Hugging Face’s [Community Computer Vision Course](https://huggingface.co/learn/computer-vision-course/en/unit0/welcome/welcome#meet-our-team). I helped write **Fundamentals of Computer Vision**, including a comparison of images, video and other types of data.

## What changes when you add time?

Imagine looking at a photo of a tennis match. You can point to the ball, pick out the white lines and see where the net is. Now try to work out which player hit the ball last.

<figure class="frames">
<figcaption>Read the frames from left to right.</figcaption>
<div class="sequence" aria-hidden="true"><span></span><span></span><span></span></div>
<label><input type="checkbox"> Reverse the frame order</label>
<p aria-live="polite">The ball moves <span class="forward">from the far court to the near court</span><span class="reverse">from the near court to the far court</span>.</p>
</figure>

The middle frame stays exactly the same when you reverse the sequence. The answer changes because you can now compare the ball’s position before and after it crossed the net. That’s a useful way to see why a model that can find a ball in every frame still needs information about the order of those frames to work out its direction.

## Writing the lesson

I put together a table comparing images, video, audio and tabular data. One way to see the difference is to shuffle the rows in a spreadsheet of match results. You can still count how many matches each player won. Shuffle the rows of pixels in a photo, though, and you might struggle to recognise the court. Choosing examples like these was part of the challenge of writing for beginners.

[Read the image lesson](https://huggingface.co/learn/computer-vision-course/en/unit1/image_and_imaging/image#difference-between-image-and-video) · [See our original draft on GitHub](https://github.com/huggingface/computer-vision-course/pull/73)
