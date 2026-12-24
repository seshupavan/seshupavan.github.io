---
title: Multimodal mental health assessment
date: 2025-01-15
---

I was the product engineer on **FullCircle**, a prototype our team, RO Hackers, built for the MEXA hackathon. We placed third out of 22 teams.

## The problem

How do you remember what made last Tuesday difficult when your psychologist asks how you’re feeling today? Young people in rural and remote Australia can wait weeks between appointments, then have just one session to explain what happened.

We asked ReachOut’s clinical advisers what would help them prepare for those conversations.

## Our approach

We designed a daily check-in that young people could answer with a short video, a voice note or text. With their permission, FullCircle could also look for patterns in speech and facial expressions. A weekly report would give their psychologist a starting point for the next conversation, with suggested topics and links back to the check-ins.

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

Our React Native prototype sent video to a FastAPI backend. We compared the facial movements Py-Feat detected in a sample video with what we could see ourselves. The prototype still needed clinical validation.

## My contribution

I wrote two Python notebooks for text and speech. In the first, I asked Gemini Flash to summarise written check-ins without guessing at a diagnosis. In the second, I paired a Gemini transcript of a voice note with Hume AI’s analysis of the speaker’s tone.

I stutter, so I paid particular attention to pauses. A transcript can miss a pause entirely, while a model analysing tone might read too much into it. That’s why I wanted typing to be an equal option from the start.

[Explore my notebooks](https://github.com/seshupavan/fullcircle/tree/main/notebooks) · [See the team’s code](https://bitbucket.org/inspirefoundation/mexa-hackathon/src/main/) · [View the submission deck](https://airtable.com/app3qpCRLWwTWEy6S/shrel1FAU9sB7zypZ?detail=eyJwYWdlSWQiOiJwYWc2c1Bydm5LQXVjbXI4cyIsInJvd0lkIjoicmVjQTFDNmZkMGp6YjFkTHciLCJzaG93Q29tbWVudHMiOmZhbHNlLCJxdWVyeU9yaWdpbkhpbnQiOnsidHlwZSI6InBhZ2VFbGVtZW50IiwiZWxlbWVudElkIjoicGVsQVlySkw0dGhqTkZkUVMiLCJxdWVyeUNvbnRhaW5lcklkIjoicGVsMEtzdTJrWWUxcjZ6TnQifX0)
