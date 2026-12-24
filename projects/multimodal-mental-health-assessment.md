---
title: Multimodal mental health assessment
date: 2025-01-15
---

I stutter. If I pause halfway through a voice note, I might know exactly what I want to say and still take a few seconds to get the word out. I was curious about what a model listening to that recording would make of the pause.

I got to explore that question as the product engineer on **FullCircle**, a prototype my team, RO Hackers, built for the MEXA hackathon. We placed third out of 22 teams.

## Between appointments

Young people in rural and remote Australia can go weeks between appointments with a psychologist. Say you fell out with a friend on the way home from school. Three weeks later you might be friends again and never think to bring it up.

We asked ReachOut’s clinical advisers how they prepared for appointments and what they wished they knew before a session. We designed FullCircle around a short daily check-in. You could type a few lines, leave a voice note or record a video.

<div class="fullcircle">
<figure>
<a href="../images/fullcircle-check-in.png"><img src="../images/fullcircle-check-in.png" width="390" height="844" alt="FullCircle video check-in with a prompt from the psychologist and a button to finish recording."></a>
<figcaption>Daily check-in</figcaption>
</figure>
<figure>
<a href="../images/fullcircle-report.png"><img src="../images/fullcircle-report.png" width="1512" height="1132" alt="Mock weekly email showing a trend chart and suggested discussion topics, including sleep and family relationships."></a>
<figcaption>Weekly report for the psychologist</figcaption>
</figure>
</div>
<p class="mockup-note">Mockups with sample data. Select either image to enlarge.</p>

In our mockup, Mel’s psychologist gets a weekly email suggesting a few things to talk about. One of them is sleep. The idea was to let the psychologist go straight to the check-ins where Mel mentioned it.

In our React Native prototype, you could record a video, play it back and send it to our FastAPI server. We also tried Py-Feat on one sample video and compared the facial movements it picked up with what we could see ourselves.

## What I worked on

I wrote two Python notebooks. In the first, I used Gemini 1.5 Flash to summarise sample check-ins. In one of them, a student finally understands a maths lesson they’ve struggled with for weeks.

You could sum that up as “had a good day” and lose the best part of the story. The teacher took the time to walk them through the problem, and the student felt confident enough to answer a question in class. That’s the detail I wanted the summary to keep. I asked the model to stick to what the student shared and avoid suggesting a diagnosis.

For the second notebook, someone who stutters gave me permission to use a voice note. I left the recording out of the public repository at their request. I used Gemini to transcribe it and Hume AI to analyse the speaker’s tone. I then gave Gemini the transcript alongside the five emotions Hume scored highest.

We’d need to test the idea with young people and psychologists before using it in a session. Even with those scores in front of me, I’d still have to ask the speaker why they paused. And on days when getting a few words out takes a lot of effort, I’d want to be able to type my answer.

[Explore my notebooks](https://github.com/seshupavan/fullcircle/tree/main/notebooks) · [See the team’s code](https://bitbucket.org/inspirefoundation/mexa-hackathon/src/main/) · [View the submission deck](https://airtable.com/app3qpCRLWwTWEy6S/shrel1FAU9sB7zypZ?detail=eyJwYWdlSWQiOiJwYWc2c1Bydm5LQXVjbXI4cyIsInJvd0lkIjoicmVjQTFDNmZkMGp6YjFkTHciLCJzaG93Q29tbWVudHMiOmZhbHNlLCJxdWVyeU9yaWdpbkhpbnQiOnsidHlwZSI6InBhZ2VFbGVtZW50IiwiZWxlbWVudElkIjoicGVsQVlySkw0dGhqTkZkUVMiLCJxdWVyeUNvbnRhaW5lcklkIjoicGVsMEtzdTJrWWUxcjZ6TnQifX0)
