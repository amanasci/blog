---
layout: posts
date: 2026-12-11
title: "How I'd Start Learning AI and Astronomy as an Undergrad"
categories:
    - technical
keywords:
    - astronomy
    - artificial intelligence
    - undergraduate research
    - learning
    - galaxy morphology
synopsis: "Pick a direction, find the papers that shaped it, turn one paper into a curriculum, and run an experiment of your own."
abstract: >-
    If I were starting out in AI and astronomy as an undergrad, I would pick a question I was
    curious about and find a paper that gets me closer to it. I would use AI to work backward
    from the paper, learn what I was missing, and help me run a small experiment. The process
    gives me a way to practise asking better questions as models get better at answering them.
---

Suppose you're in your second year of undergrad. You've taken some physics and written a bit of Python. You're interested in AI and astronomy, and you keep hearing that by the time you finish a PhD, AI might be better than you at reading papers, writing code, and coming up with experiments. What do you do on Monday?

I'd pick a direction and find a paper I wanted to understand. I probably wouldn't understand much on the first pass. That's where I'd use AI to work out what to learn, what I could try with the tools I already had, and whether the thing I was curious about was even the right question.

## Step one. Decide on a direction

“I want to learn AI and astronomy” is an interest. To turn it into a direction, pick something you'd actually like to look at. Maybe it's a star that dips in brightness, a spectrum with a line you can't explain, or a galaxy whose spiral arms seem to disappear in a blurrier image. I'd go with that last one. How much of the shape we assign to a galaxy depends on how well the telescope can see it?

You can commit to a question for a few weeks and see where it takes you. The galaxy question might send you toward optics if you're curious about where the blur comes from, or toward machine learning if you want to know which features a classifier is using. Either way, you have a reason to open a particular paper this afternoon.

**Prompt to pick a direction**

> I'm an undergrad interested in [topics]. I've taken [courses], I can do [coding or maths skills], and I have [time and equipment]. Ask me what I'd actually enjoy looking at or measuring. Then suggest three narrow research directions. For each, give me one question, one plot or measurement I could try with public data, and the first thing I'd need to learn. Help me choose one to try for the next few weeks.

## Step two. Use AI to find good papers

Once I have a direction, I want to know how people got there. This is something AI with access to a literature search is good at. It can pull together highly cited papers and put them in chronological order. I would also ask it to explain what changed between papers and to include a recent follow-up, since newer papers have had less time to collect citations. For astronomy, I would check titles, years, and counts in a bibliographic database such as ADS. [ADS guide to sorting search results](https://adsabs.github.io/help/actions/#sort-results)

For the galaxy question, a short reading path could go from Bamford and colleagues' study of how galaxy classifications depend on factors such as size and redshift, to Galaxy Zoo 2's more detailed volunteer classifications, to Galaxy Zoo DECaLS, where deeper images made faint features easier to see. I would pick one paper from that list and keep the other two handy for when I wanted to know what came before or what people did next. [Bamford et al. (2009)](https://arxiv.org/abs/0805.2612), [Willett et al. (2013)](https://arxiv.org/abs/1308.3496), [Walmsley et al. (2022)](https://arxiv.org/abs/2102.08414)

**Prompt to build a reading list**

> My question is [question]. Search ADS or another scholarly index for papers that address it. Give me three to five papers in publication order, including a highly cited early paper and a more recent follow-up. For each, include the title, authors, year, DOI or arXiv link, and one sentence on how it connects to the others. Give a citation count only if you can verify it, and name the source. If you can't search directly, give me search terms I can use and help me sort the results I bring back. Which paper would you give an undergrad first, and where should they start reading?

## Step three. Reverse engineer a paper

Give the paper a shot. Read the abstract, glance at the figures, and read the conclusion. There's a good chance most of it will go over your head. I'd write down one thing I think the authors did and put a question mark next to everything I'm guessing. Then I'd give the paper to AI and ask it to work backward from the result. What do I need to know to follow this argument? What does each of those ideas depend on?

Take Galaxy Zoo DECaLS. Say I'm looking at the comparison between shallower and deeper images and I want to explain why a faint feature can show up in one and vanish in the other. I need to understand image depth, how it differs from sharpness, and how volunteer answers turn into a measurement of visible structure. Those are my first lessons. Once I can explain that comparison, I can work through the next figure or the methods section. If I wanted to understand the whole paper, I'd build the curriculum one result at a time.

**Prompt to turn a paper into a curriculum**

> I've attached [paper]. I know [background], and here's what I got from my first skim [notes]. What would I need to learn to understand this paper fully? Start with [figure, section, or claim]. Work backward from that result to the concepts, maths, data, and methods it depends on. Put the prerequisites in the order I should learn them and point to where each one appears in the paper. Tell me what I need for this result and what I can save for later. Give me a short exercise for each prerequisite, then tell me what to reread. If you can't see a page or figure, ask me to paste it.

## Step four. Use AI to find resources or teach you

Sometimes I learn faster with a chapter and a pencil. Sometimes I want someone to explain one idea in three different ways until I can see where I was getting confused. AI can help either way. For the galaxy paper, I might ask for a short reading on signal-to-noise, then get the model to walk me through two toy images. In one, the same spiral is blurrier. In the other, it's noisier. Before it generates either image, I'd try to predict what would happen to the arms.

This is also why I think we should try to become polymaths. By that I mean learning enough about several subjects to bring one into another. Optics gives me a way to imagine what happens to light on its way to the camera. Statistics makes me ask which features I can recover from a noisy image. Machine learning makes me wonder whether the classifier has picked up the shape of the galaxy or the sharpness of the image. Each gives me a question I might never have asked from inside the others.

When I say thinking is getting cheap, I mean I can ask a model for twenty plausible explanations in less time than it takes me to come up with three. I want to get better at imagining what could be happening and asking the question that would tell me which explanation to take seriously. Learning across fields gives me more to imagine with.

**Prompt to learn the next concept**

> I need to learn [concept] to understand [specific result]. I already know [background], and I learn fastest through [reading, worked examples, or hands-on exercises]. If I'm reading, find one or two resources with links and tell me exactly where to start. If you're teaching me, give me one small example tied to the paper, ask me to predict what happens when we change something, and wait for my answer. End by asking me to explain how the concept shows up in the original figure.

## Step five. Experiment

Fuck around and find out. A small experiment on existing data is cheap enough that you can try it this afternoon. AI can write the code. You still have to look at what comes out and decide what to ask it to do next.

Say I want to know how much blur affects a galaxy classifier. I'd run a simple classifier on a set of labelled galaxy images it hasn't trained on, then run the same classifier on progressively blurred copies of those exact images. I'd keep the labels and model fixed and plot which predictions flip as blur increases. Before asking for code, I'd write down a prediction. I expect faint spiral arms to disappear first, so I'd look at the images that flip early and check whether that's actually what I see. [Galaxy Zoo DECaLS image dataset](https://huggingface.co/datasets/mrJordi0/galaxy-zoo-dataset)

Say accuracy drops. It would be tempting to ask the agent to sweep over blur, noise, and brightness and write up whatever pattern it finds. I'd open a few images first. If some guesses flip on galaxies whose arms I can still see, maybe the classifier was using sharp edges elsewhere in the frame. I'd ask for one follow-up that could help tell those explanations apart. If I couldn't yet explain what a blur test tells me about real telescope images, I'd go back to the optics. Doing experiments is cheap. Understanding them and steering them takes work.

**Prompt to run the first experiment**

> Help me build a notebook to test [question]. My hypothesis is [prediction], and I'm using [dataset or paper]. Before you write code, propose one baseline, one change to make, one plot, and a sanity check. Tell me what result would count against my prediction. Wait for me to pick the design, then write the code in small steps so I can inspect the inputs and outputs.

**Prompt to decide what to do next**

> Here's my prediction, what I actually ran, and the plot I got. Give me two explanations that fit the evidence, including a possible measurement or code problem if you see one. For each, say what I should expect to see in a handful of individual examples. Suggest one follow-up that would distinguish the explanations. Leave the choice of the next run to me.

If I had an hour on Monday, I'd pick one question, find one paper, and open one figure. By Friday, I'd like to be able to explain that figure and name one thing I'd change to see what happens. That would give me a reason to open the next paper, even if the model could read it faster than I ever will.
