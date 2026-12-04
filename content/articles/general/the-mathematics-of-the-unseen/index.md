---
title: "The Mathematics of the Unseen"
date: 2026-12-04T00:00:00+03:30
description: "From black holes to the interiors of distant objects, scientists use mathematics to reconstruct what they cannot directly observe. But how do they know which parts of those reconstructions are real?"
dek: "From black holes to the interiors of distant objects, scientists use mathematics to reconstruct what they cannot directly observe. But how do they know which parts of those reconstructions are real?"
articleType: "general"
topics: ["Mathematics", "Physics", "Inverse Problems", "Philosophy of Science"]
cover:
  image: "banner.png"
  alt: "A blurred grid of luminous characters over blue, orange, and green bands"
---

On April 10, 2019, astronomers unveiled an image that seemed to show the impossible: a black hole. Against a dark background, a fiery ring surrounded an almost circular patch of darkness. The image came from the center of the galaxy Messier 87, where an enormous black hole is surrounded by matter hot enough to emit radio waves. It quickly became one of the most recognizable pictures in the history of astronomy.

Yet the telescopes that produced it had never taken such a picture. Spread across Earth, the observatories of the Event Horizon Telescope had recorded radio signals. By comparing signals from pairs of telescopes, researchers obtained information about the distribution of radio brightness in the distant sky. The measurements did not specify the brightness of every point. Turning them into an image required mathematics.

The scientists faced an unusual challenge. Their task was not simply to make the sharpest image possible, but to determine whether the features that emerged from their calculations were features of the sky. Was the ring really there? How accurately could its size be measured? Were the bright patches around it equally reliable? And what, exactly, could the ring reveal about the black hole itself?

These are different questions, even though they arise from a single picture. The [original imaging study](https://arxiv.org/abs/1906.11241) investigated how the answer changed when researchers used different methods to reconstruct the same source. Beneath that technical exercise lies a problem that reaches well beyond astronomy: how can we acquire knowledge of things that we cannot directly inspect?

Mathematicians call the task an inverse problem. It is one of the ways in which science turns the visible consequences of nature into knowledge of its hidden workings.

## Reading Nature Backward

Suppose you know the shape of an object and the direction from which a lamp illuminates it. You can work out the shape of its shadow. This is a forward problem: from a specified cause, predict an observable effect. Now reverse the situation. You can see the shadow, but the object casting it is hidden. Can you recover its shape?

A sphere and a suitably oriented cylinder can both cast a circular shadow. Knowing that the outline is a circle tells you something about the object, but it does not tell you whether the object is spherical. A shadow cast from a second direction might help. Making a more precise drawing of the original circle would not necessarily do so.

Inverse problems arise wherever scientists must reason backward in this way. A seismologist studies waves that have traveled through Earth to infer something about its interior. An astronomer measures the changing motion of a star to investigate an unseen companion. A CT scanner measures the attenuation of X-rays along many paths to estimate the distribution of material inside the body. The effects differ, but the mathematical direction of inquiry is similar.

I encountered this problem during my master's research on metal artifacts in computed tomography. Metal can interfere with the relationship between the measured X-ray signals and the reconstructed image, producing streaks that obscure the structures under investigation. An algorithm may reduce those streaks and make the image clearer. But clarity is not, by itself, a demonstration that a newly visible structure is actually present. That takes evidence about how the reconstruction behaves when such a structure is present or absent.

The difficulty is not always that our measurements are noisy. Sometimes the information we want is absent even from ideal measurements. Mathematics can tell us when that is the case.

## Two Worlds, One Gravitational Pull

Consider two imaginary planets. Both are perfectly spherical, isolated and at rest. They have the same outer radius and the same total mass. One is made of material distributed uniformly throughout its volume. The other has a hollow center surrounded by a denser shell.

Place a small test object outside either planet, at the same distance from its center. The gravitational pull will be identical. Move the object farther away, closer to the surface or around to the other side. According to [Newton's shell theorem](https://mathworld.wolfram.com/NewtonsShellTheorem.html), the exterior gravitational field of a spherically symmetric mass distribution depends on its total mass, not on how that mass is distributed radially within the sphere.

No improvement in the precision of those exterior gravity measurements could tell us which planet had the hollow center. Even a perfect map of the field outside the planets would leave the distinction unresolved. The information about the interior has been lost in the passage from cause to observable effect.

Philosophers call this kind of difficulty underdetermination: the evidence leaves more than one account of the physical system open. The mathematical ambiguity in this example is exact, not just a consequence of imperfect instruments.

Yet it would be a mistake to conclude that the planets are unknowable. The same measurements that fail to identify their interior can reveal their total mass, given the gravitational law and the distance from the center. There is an important difference between not knowing everything about an object and not knowing anything about it.

This distinction suggests a different way of evaluating scientific reconstructions. Rather than asking whether a complete model is correct, we can ask which properties of the object the available measurements can distinguish. To learn about the arrangement of matter within our imaginary planets, we would need a different kind of information — perhaps about how the bodies respond to rotation or how waves propagate through them.

The limitation is specific to a question and a way of observing. That is why the choice of experiment can matter more than the precision of the instruments.

## A Different Way to Look

For decades, physicists were troubled by another puzzle. Experiments detected fewer electron neutrinos from the Sun than models of its interior predicted. Neutrinos are particles that interact so weakly with matter that most pass through Earth without leaving any trace. An enormous number stream past us every second, yet detecting them requires extraordinary ingenuity.

The missing electron neutrinos presented scientists with competing possibilities. Perhaps their understanding of the Sun was wrong and it produced fewer neutrinos than expected. Or perhaps some electron neutrinos were changing into other types, known as flavors, during their journey to Earth. An experiment sensitive only to electron neutrinos could register a deficit in either situation.

At the Sudbury Neutrino Observatory in Canada, a detector filled with heavy water offered a way to separate these possibilities. Researchers could measure different kinds of interactions between neutrinos and the detector material. One reaction was sensitive to electron neutrinos, while another responded to the combined flux of the three active neutrino flavors. The distinction did not come from identifying the flavor of each individual particle; it came from extracting the contributions of different kinds of events statistically.

In [results published in 2002](https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.89.011301), the collaboration reported evidence for a substantial non-electron component of the solar neutrino flux, with the measured total active flux consistent with predictions from solar models. The result strongly supported the transformation of solar electron neutrinos into other flavors.

The researchers had not merely measured the original deficit more accurately. They had introduced another kind of observation whose response differed between the competing explanations. The new measurement made a previously hidden physical distinction accessible.

This is one of the great powers of inverse thinking. Identifying what an experiment cannot reveal can suggest what the next experiment should measure. A mathematical limitation becomes a guide to discovery.

## When Agreement Is Not Enough

Even when scientists obtain a reconstruction, another difficulty remains. Many possible procedures can turn a record into an estimate of a physical object. Some favor smooth surfaces; others favor sharp boundaries or simple patterns. Such choices can suppress the effects of noise or select a usable answer when the measurements alone do not determine one. In inverse theory, many of these techniques fall under the heading of regularization.

The additional assumptions need not be arbitrary. They can express knowledge gained from previous experiments or from well-established physical principles. But a feature favored by a reconstruction procedure does not become a discovery merely because the resulting image looks convincing.

One way to investigate this dependence is to compare different reconstruction methods. Agreement can be powerful. It can also be deceptive. Imagine two thermometers that both report 23 degrees when the actual temperature is 20. If both were calibrated against the same faulty reference, their agreement is evidence of consistency, not accuracy. A third instrument that uses a different reference might provide more valuable information precisely because it disagrees.

The same logic applies to mathematical reconstruction. Two algorithms can arrive at similar answers because they share a physical assumption or overlook the same possibility. Their agreement matters most when the methods would have responded differently to a relevant source of error. Merely counting the number of agreeing reconstructions is not enough.

This is why the Event Horizon Telescope's [imaging comparisons](https://authors.library.caltech.edu/records/d6ns1-m4g65) were so important. Four teams initially worked without comparing their images. The collaboration also tested imaging procedures on simulated observations of different source shapes, including shapes without rings. A procedure that always produced a ring would offer little evidence for an actual ring in M87. A procedure that could recover different shapes under comparable observing conditions provides a more informative test.

A [later analysis of observations from April 2018](https://doi.org/10.1051/0004-6361/202347932) found a ring of similar angular diameter, with changes in the orientation of its bright emission. The overall scale persisted, even though the appearance was not identical. The result illustrates a central lesson of reconstruction: a difference between two images need not invalidate the physical properties that they share, and agreement on one property does not settle all the others.

## What a Reconstruction Can Tell Us

Return to the black hole. There is a difference between establishing that the radio emission has a ring-like structure, estimating its angular size and inferring the mass of the object responsible for it.

The first two claims concern the distribution of radio brightness. The third needs additional physics: an account of how light travels in the gravitational field and how the emitting material produces the observed structure, together with an estimate of the source's distance. The [EHT's mass analysis](https://doi.org/10.3847/2041-8213/ab1141) used such connections to relate the observed angular scale to the black hole's gravitational scale. The glowing ring is not the event horizon itself; the dark center is a feature of the brightness distribution whose physical interpretation requires a model of the source.

None of this diminishes the achievement of imaging a black hole. It clarifies what that achievement consists in. The evidence for the ring's overall size and the evidence for a particular interpretation of its finer structure need not be equally strong. Even a single, beautifully reconstructed image can embody several different scientific claims, each with its own evidential history.

That idea is at the heart of my book, *Inverse Problems and Physical Reality*. A mathematical reconstruction is a possible description of a physical system. To turn it into knowledge, scientists must establish what the description says about the world and whether their observations, together with independently supported assumptions, can actually distinguish that claim from credible alternatives.

Scientific objectivity, on this view, does not require removing all models from science. Models are often precisely what enables measurements to tell us anything about inaccessible objects. What matters is whether their consequential assumptions can be examined and tested, and whether scientists are willing to revise the claims when those tests reveal a weakness. Even strong evidence does not guarantee truth; it can establish good reasons to believe a particular physical claim while leaving other questions open.

We may never inspect the interior of a star as we inspect the contents of a box. But we can measure its oscillations, test our descriptions of how they arise, and learn about the material through which they travel. We may not recover every detail. Sometimes a single well-supported fact about the hidden system is a remarkable achievement.

The unseen world is not necessarily beyond our knowledge. Its accessibility depends on the traces it leaves and on our ability to understand what those traces can, and cannot, reveal.

**Author’s note.** For a fuller treatment of the mathematics and philosophy discussed here, see [*Inverse Problems and Physical Reality*]({{< relref "/books/original-book" >}}).
