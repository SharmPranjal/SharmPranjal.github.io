---
layout: about
title: about
permalink: /
subtitle: Ph.D. Student, Aerospace Engineering · <a href='https://umich.edu/'>University of Michigan, Ann Arbor</a>

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p>Department of Aerospace Engineering</p>
    <p>University of Michigan, Ann Arbor</p>

selected_papers: true # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: true # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

I study how teams of agents can learn and coordinate when no single agent has the full picture. I am a Ph.D. student in Aerospace Engineering at the University of Michigan, working with [Prof. Vasileios Tzoumas](https://vasileiostzoumas.com/) in the Intelligent Robotics and Autonomy Lab.

My main goal is to develop **scalable methods for learning and coordination in multi-agent systems**: methods that keep working as teams grow and come with guarantees on how the team performs. More broadly, I am interested in **distributed intelligence**: how a team of agents that each sense, learn and decide locally can act intelligently as a whole. That includes what makes each agent intelligent in the first place: how an agent builds on its past experience, how agents can divide tasks and responsibility among themselves, and how to verify that a group of agents does what it was designed to do. I approach these questions with tools from online learning, optimization and control theory, and I want to carry the results into robotics at large.

So far, my work has studied **online multi-agent submodular coordination**: agents choose actions over time to optimize a shared team objective with diminishing returns, while the environment changes in ways they cannot predict in advance. Within this setting, I have dealt with agents that act at different rates, communicate with heterogeneous delays, and use predictions of the future. I prove how each of these affects the team's performance, and I test the algorithms in multi-robot target tracking and monitoring. Beyond robots, I am interested in teams of AI agents as a route to intelligence: whether coordinated AI agents can solve problems that none of them could solve alone, and what coordination methods can be developed to help them get there.

**Research interests:** multi-agent systems · distributed intelligence · distributed coordination and learning · scalable multi-agent learning · online learning and bandits · submodular optimization · learning with predictions · multi-robot systems · coordination among AI agents

Before my Ph.D., I completed my B.S.E. and M.S.E. in Aerospace Engineering at Michigan, where I also worked on electrospray thruster inference and low-thrust trajectory guidance in the Space Systems Lab, and on verified robot software in the MARVeLus project.
