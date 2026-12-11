---
layout: project
title: "3260 System Dynamics"
description: Designing a disturbance rejection controller for a model airplane subjected to a vertical gust.
technologies: [Dynamic modeling, Feedback control, Disturbance rejection]
icon: bi-airplane
---

For our System Dynamics project, we modeled an airplane as a horizontal cylinder and represented a vertical gust as a force applied at the front. Because the force acted ahead of the center of mass, it could both push the airplane vertically and cause it to pitch.

We used this model to design a disturbance rejection controller that counteracted the gust's effect on the airplane's motion. The simplified model let us focus on how the location of the gust shaped the airplane's response and what the controller needed to correct.

## Final report

My role in PlaneX was to design the pitch-attitude controller and develop the PD and PID control laws using the transfer-function model.

[Read the PlaneX group report (PDF)]({{ "/assets/3260_PlaneX.pdf" | relative_url }})
