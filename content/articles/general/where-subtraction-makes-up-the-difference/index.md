---
title: "Where Subtraction Makes Up the Difference"
date: 2026-12-02T00:00:00+03:30
description: "Two evenly spaced lists can produce a surprisingly tangled set of sums and differences. A proposed proof of Chu’s conjecture shows how to keep count when the results overlap."
dek: "Two evenly spaced lists can produce a surprisingly tangled set of sums and differences. A proposed proof of Chu’s conjecture shows how to keep count when the results overlap."
articleType: "general"
topics: ["Mathematics", "Additive Combinatorics"]
sourceDocument: "chu-article.docx"
companionArticle: "/articles/specialized/the-union-of-two-arithmetic-progressions-is-not-sum-dominant"
---

Pick two numbers from 0, 1, 2 and 4. You can pick the same number twice. If you’re trying to add to 4, you have choices. You can use 0 and 4, or you can use two 2s. On a list of the answers you can make, though, 4 gets a single entry. Now try subtracting. Both 2 minus 1 and 1 minus 0 give 1, which also gets a single entry. How many entries does each list end up with?

Addition produces eight, from 0 through 8 with a gap at 7. Subtraction produces nine, every integer from −4 to 4. There’s a good reason to expect subtraction to come out ahead. Turning a pair around leaves its sum alone, while reversing a subtraction changes the sign whenever the numbers differ. But the arithmetic also shows how that advantage might slip away. The same difference can turn up over and over, and each repetition contributes nothing to the final tally.

<figure class="article-figure">
<img src="figure01.svg" alt="For the input 0, 1, 2, 4, a sum line shows eight results and a difference line shows nine. Two ways to make 4 and two ways to make 1 are highlighted." loading="lazy">
<figcaption>Each mark represents one distinct answer. The sum 4 and the difference 1 each have several routes to the same mark.</figcaption>
</figure>

With eight carefully chosen numbers, the count goes the other way. Take 0, 2, 3, 4, 7, 11, 12 and 14, an example documented in [Peter Hegarty’s study of sets with more sums than differences](https://www.impan.pl/shop/en/publication/transaction/download/product/83466). There are 26 distinct sums and 25 distinct differences. For instance, the biggest positive difference is 14, but 13 never appears. Neither does −13. One absent distance takes two signed differences with it. The sums have holes of their own, but fewer answers are lost from their possible range in this example. Sets where addition wins are called *sum-dominant*, or MSTD sets, short for “more sums than differences.”

Some arrangements make a tie inevitable. In the list 0, 3, 6, 9, each term is three more than the previous one. Such a list is an *arithmetic progression*. Turn this one around by replacing each term with 9 minus that term and you get the same four numbers. As a result, subtracting a term gives the same menu of answers as adding a term and then taking away 9. The lists of answers simply sit in different places on the number line. Every finite arithmetic progression has this kind of mirror symmetry.

What happens if you put two progressions together? They can have different steps and different centers, and the two lists can share some of their terms. The combined set may have lost the symmetry that made the tie automatic. Yet in [his 2019 paper on when sets are not sum-dominant](https://cs.uwaterloo.ca/journals/JIS/VOL22/Chu/chu5.pdf#page=14), Hùng Việt Chu conjectured that two finite progressions of nonnegative integers could never give addition the edge.

Chu [proved the equal-step case in 2020](https://math.colgate.edu/~integers/u87/u87.pdf), allowing real numbers in the progressions. In 2026, [Manish Kumar, Mohan and Ram Krishna Pandey proved the case of strictly separated progressions](https://math.colgate.edu/~integers/aa58/aa58.pdf), where every term of one comes before every term of the other. They also proved cases in which the ranges overlap, under further conditions. An unpublished manuscript by Omid Zare proposes a proof for all pairs of finite progressions, including those with real steps and starting points. Its central idea is to count the overlaps that can change the outcome and show where the comparison makes up for them.

## Counting what overlaps

Take the lists 0, 2, 4, 6 and 1, 4, 7. On the sum side there are three ways to pick the two inputs. Both can come from the first list, both from the second, or one from each. Call the first two kinds *within-list* sums and the third kind *mixed* sums. On the difference side, the mixed pairs split into two groups according to which list supplies the number you subtract. A single answer can belong to several groups. Even the input 4 belongs to both lists.

The two groups of mixed differences look promising for subtraction. But each has exactly the shape of the mixed sums. To see why, imagine holding the first input fixed while choosing from the second progression in reverse order. Subtracting the second input now runs through the same pattern as adding it in forward order, shifted by a constant. The same reasoning works if you reverse which list supplies the subtracted term. Subtraction gets two copies of a pattern that addition gets once. How much that helps depends on where the copies land and what’s already there.

Zare’s manuscript shifts the entire sum and difference lists by different amounts to compare them on a common scale. Sliding a whole list changes its coordinates and preserves its count. For the example above, subtract 1 from every sum and add 7 to every difference. Two rows now line up exactly on both counting sheets. One is the mixed-sum pattern, which the proof uses as a baseline. The other comes from operating within the second progression. To go from the sum sheet to the difference sheet, slide the first progression’s within-list row two places to the right and add a copy of the baseline that has also been slid two places.

That alignment gives an exact way to compare the two totals. The manuscript counts three effects. A duplicate between the two within-list difference rows costs one if the shared value lies outside the baseline. Values already in the baseline have already been accounted for. A duplicate between the two within-list *sum* rows, also outside the baseline, helps subtraction by reducing the number of distinct sums. Finally, the shifted copy of the baseline contributes wherever it lands on a value absent from all the other difference rows. Those two gains, less the difference-side loss, give the difference between the totals.

<figure class="article-figure">
<img src="figure02.svg" alt="In shifted coordinates, the baseline ends at 12. The two within-list difference rows share 1 and 13 outside the baseline. The shifted mixed row adds 14, and the within-list sum rows share 1 outside the baseline. The totals tie at 15." loading="lazy">
<figcaption>In this example the two kinds of compensation are both needed. The shifted mixed row adds 14 to the difference count, while a shared 1 reduces the sum count. Together they offset two difference-side overlaps. The coordinates are shifted as described above.</figcaption>
</figure>

On the difference sheet, the two within-list rows meet at 1, 7 and 13. The baseline already contains 7. The other two values account for the two losses in the comparison. The extra copy of the mixed pattern reaches 14, beyond the baseline’s endpoint of 12. Neither within-list difference row reaches 14, so it contributes once, cleanly. That still leaves a loss to cover. On the sum sheet, however, the two within-list rows both contain 1 outside the baseline. In ordinary sums that’s 2, which you can make either as 0 plus 2 or as 1 plus 1. The two compensating effects cancel the two losses, leaving 15 sums and 15 differences.

## Why the ends matter

Getting the books to balance for one pair is easy once you can see every dot. The proof has to explain why the arithmetic keeps providing enough compensation as the steps, the lengths and the shift change. Consider the steps 2 and 3. A row spaced by twos and one spaced by threes can meet again only after six places. For steps that share no factor greater than one, the corresponding spacing is the product of the steps. So there may be a great many positions to check in principle, but the shared within-list difference values all lie on a single regularly spaced row.

This is where the Chinese remainder theorem enters. It lets the proof combine information about remainders for the two steps into information about a remainder for their product. For the mixed pattern, that amounts to finding a starting pair of term indices for each remainder class. When both progressions are long enough, the values in a class fill a run at the product spacing, with limits imposed by the ends of the two progressions. The proof can therefore locate potential losses by studying the ends of these runs. In the example, 1, 7 and 13 are six apart. The baseline reaches that run at 7, from 4 plus 3 after removing the second list’s starting offset. One step in either direction on that run takes you outside the baseline.

When both steps exceed one and the shift is smaller than their sum, at most the two ends of the shared difference row can go missing from the baseline, provided the shift is positive and the row has interior points. If both ends are missing, the two corresponding pairs of indices obey strong constraints. The manuscript recombines one index from each pair. It shows that one of the crossed combinations, using symmetry if needed, yields an overlap of the within-list sums outside the baseline. The farthest point of the shifted mixed row provides the other compensation. That is the mechanism behind the tie in the diagram.

A larger shift gives the extra mixed copy more room beyond the baseline, but an individual point out there can still be spoken for by a within-list difference. The manuscript constructs distinct points that avoid both within-list rows for the ordinary losses. In an exceptional configuration, the usual choice no longer works. There the proof limits how many losses are possible and finds enough distinct points as a group. The argument needs a guarantee about the total, and in this case that guarantee comes from counting the available points together.

Other step sizes call for other parts of the argument. If the integer steps share a divisor, the manuscript uses remainders to identify which rows can even meet. With even steps and an odd offset, for instance, within-list results are even and mixed results are odd, though the two mixed difference rows can still collide. The manuscript handles that case separately. For real steps, it builds an integer model of the finite lists that preserves their spacing patterns and keeps exactly the same coincidences within each operation. That uses the idea behind [Melvyn Nathanson’s work on finite integer models](https://www.theoryofnumbers.com/melnathanson/pdfs/nath2018-176.pdf#page=13).

If the proposed proof withstands specialist scrutiny, two progressions will mark a precise boundary. The eight numbers that gave addition its win can be assembled from three progressions — the trio 0, 2, 4, the trio 3, 7, 11 and the pair 12, 14. With two progressions, the manuscript argues, the repetitions that threaten subtraction always come with enough compensation. The decisive feature is the placement of the repeats. Simply giving subtraction more ways to make an answer was never enough.
