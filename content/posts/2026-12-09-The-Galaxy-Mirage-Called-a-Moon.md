---
layout: posts
date: 2026-12-09
title: "The Galaxy Mirage Called a Moon"
categories:
    - technical
keywords:
    - astronomy
    - galaxy morphology
    - vision models
    - segmentation
    - evaluation
    - distribution shift
synopsis: "A small experiment with Cactus Compute's Mirage on galaxy classification and segmentation."
abstract: >-
    I used astronomy to probe how a compact vision model handles imagery outside its usual demos.
    I tested it on two tasks with reference labels and masks.
    Mirage defaulted to one morphology when forced to choose, and a classifier trained on
    its scores recovered some signal. A simple image classifier still did better. The
    segmentation experiment showed how a plausible outline can come with a very wrong label.
---

One of the better galaxy masks in this experiment came back with the label “moon.”

The outline was surprisingly reasonable. It followed the elongated patch of light in the middle of the image and overlapped the reference mask with an intersection over union of about 0.71. If I had looked at that image alone, I might have thought the model was quite good at this.

I came across [Mirage](https://huggingface.co/Cactus-Compute/mirage), a small vision model from Cactus Compute that runs locally, and wondered what it would make of a galaxy. Could it tell an elliptical from a spiral? Could it draw an outline around either one? I tried both, and the results were more interesting than I expected.

## Why use astronomy as a testbed?

Why point a general-purpose vision model at a galaxy in the first place?

If a company is building a small model to run on a phone, there are obvious reasons to spend time on reading a receipt, finding an object in a photo, or pulling information out of a document. You can imagine who would use each feature and what it would save them. It is harder to make that case for telling an edge-on spiral from an elongated elliptical. Much of what draws me and others to astronomy is curiosity. We want to know what is out there and how it got that way. The answer can be worth finding even when there is no immediate product or practical use for it.

That difference in incentives is part of what makes astronomy interesting as a test. The questions astronomers care about can be far from the ones a company has a reason to optimize for. And the images themselves are different. A galaxy can be a faint patch against dark sky, with a bright foreground star nearby and a disk whose edge fades gradually into the background. Some of the pixels that matter most are the ones you can barely see.

I think of this as a test for behavior under distribution shift. I don't know how much astronomy was in Mirage's training data, so I can't tell whether these images were outside its training distribution in the strict sense. What I can do is give it survey cutouts with published labels and masks and see what happens. Does the model hesitate? Does it keep choosing the same answer? Does it draw a plausible shape and give it a name borrowed from a more familiar image? Those are different ways of getting the task wrong, and they tell me more than a single bad score would.

## What does it mean to classify a galaxy?

Imagine that I give you a small image cutout with a galaxy near the middle. There might be other sources in the frame, and the galaxy itself might only occupy a small fraction of the pixels. The task is to say something about its visible shape. Is there a disk? Is it edge-on? Can you see a bar through the center?

For the classification experiment I used eight labels from a [Galaxy Zoo DECaLS dataset](https://huggingface.co/datasets/mrJordi0/galaxy-zoo-dataset). There were three elliptical shapes, three kinds of spirals, an irregular class, and a merger class. I took ten test images per class and gave Mirage the eight labels through its structured extraction API. The API can return a class or abstain. It also exposes the score for each option, so I could ask what Mirage would have picked if it had to give an answer.

The answer was “unbarred spiral” on all 80 images.

That gets ten images right, or 12.5%, because exactly ten images in the sample were unbarred spirals. A classifier that always picked any one class would get the same score on this sample. Mirage abstained on 70 images when allowed to do so, and three of its ten answers were correct.

## Is there any information in those scores?

One thing still bothered me. If unbarred spiral always comes first, do the scores underneath it change in a way that tells us something about the galaxy? A winning label throws away quite a lot of information. Perhaps the rest of the score vector was worth a look.

I trained a small logistic regression on the log scores from Mirage, including its abstention score. I used 96 images for training, 48 for selecting the regularization strength, and a fresh set of 80 test images. The last set excluded the earlier 80. I also trained a support vector machine on basic features computed directly from the images. These included color and brightness statistics, estimates of elongation, and, for the detailed task, histograms of oriented gradients.

| Method | Four broad classes | Eight detailed classes |
| --- | ---: | ---: |
| Mirage, forced to choose | 26.7% | 12.5% |
| Classifier trained on Mirage’s scores | 30.8% | 25.0% |
| Classifier trained on image features | 45.0% | 40.0% |

These are balanced accuracies, which give each class equal weight. For the four-class zero-shot test, I gave Mirage the four broad labels directly. Both trained score classifiers used the same eight-label score vector. The four-class gain was inconclusive on this sample. On the detailed task, the score classifier got 20 images right where the original model got ten. The simple image classifier got 32. [Holdout predictions](/blog/images/mirage-galaxies/classification-holdout.csv)

So there was some morphology information in the scores. I found it useful to run the image baseline here. Doubling 12.5% sounds promising in isolation. Once a few statistics about the image get to 40%, it becomes a much less convincing reason to use a vision model for this particular task.

## Can it at least draw the outline?

Segmentation gives us a different question to ask about the same sort of image. I used 40 Galaxy Zoo 2 validation cutouts with published galaxy polygons, taking the first 40 matching files recovered from the project’s image archive. Mirage returned a set of masks for each image. To compare a predicted mask $P$ with a reference mask $G$, I used intersection over union. [Mask Galaxy images and annotations](https://github.com/hfarias/mask_galaxy)

$$
\operatorname{IoU}(P,G) = \frac{|P \cap G|}{|P \cup G|}.
$$

The numerator counts pixels both masks include. The denominator counts all pixels either mask includes. A mask that covers the galaxy and a large patch of sky can therefore score poorly even if it contains almost every galaxy pixel.

I scored the highest-confidence mask, then asked a more generous question. If I could see the reference and pick whichever of Mirage’s masks overlapped it best, how often would I get a usable outline? That second number is an upper bound for any method that picks one of the masks Mirage already produced.

| Mask selection | Mean IoU | Images with IoU of at least 0.50 |
| --- | ---: | ---: |
| Highest confidence | 0.139 | 4/40 |
| Best overlap with the reference | 0.203 | 7/40 |

Only one of the 40 images reached 0.75 IoU, even with the best-overlap selection. Mirage used labels such as “star”, “light source”, and “moon”, and never used “galaxy” on this set. I saw the same absence of the word “galaxy” on another 32 DECaLS cutouts from the morphology dataset. Those cutouts had morphology labels, so I used them only to inspect the detections. [Per-galaxy overlap scores](/blog/images/mirage-galaxies/segmentation-scores.csv)

![Four Galaxy Zoo cutouts with the published outline and Mirage’s best-overlapping mask side by side.](/blog/images/mirage-galaxies/galaxy-masks.png "The last row is the galaxy Mirage called a moon. The first two show how much sky can end up in a mask.")

## What do I take away from this?

I'm not particularly surprised that Mirage struggled. Think about what is in one of these cutouts. Most of the frame is dark sky, and then there is a patch of light with structure inside it. In an everyday photograph, texture, color, and object boundaries can give you clues across much of the frame. Here, the difference between two classes might come down to a faint bar across a small patch of pixels.

There is a low-rank intuition here. A smooth background and a compact source can sometimes be approximated with a few dominant components. Strictly speaking, a dark background alone doesn't make an image matrix low-rank. I didn't measure the singular values in this experiment. The property I can point to in these examples is spatial sparsity. Much of the useful structure is concentrated in a small part of the image, and some of the structure we care about is faint even there.

That's what makes me interested in testing claims of generalization on these images. In classification, Mirage's winning answer stayed fixed even though the underlying scores carried some information. In segmentation, it sometimes traced the source and gave it a familiar label. Other times, its mask included so much sky that a better label would have made little difference. The galaxy it called a moon made for a good example. The other 39 images gave me a better idea of how much I could trust it.

I'm still looking for small models that can do astronomy tasks well out of the box. I haven't found one I'd reach for yet, and for these cutouts I'd start with the simple image baseline for morphology and a dedicated source segmentation method for outlines. As more small models come out, it'll be fun to give them the same galaxies and see which ones can pick up a faint spiral arm, draw a useful outline, or simply tell me when they're unsure.
