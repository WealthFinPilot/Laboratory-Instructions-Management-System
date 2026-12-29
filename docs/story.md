# The story: from a piece of steel to an instruction

*Français : [recit.md](recit.md). Back to the [README](../README.md).*

## A piece of steel arrives at the laboratory

A company makes steel plates for a bridge, or beams for a building. Before delivering, it must prove that its steel
lives up to its promise. To find out, you break a piece of it: that is the job of a **destructive testing**
laboratory.

| ![Coupons of various shapes: angle, bar, tube, plate](../images/illustrations/1-coupon.png) | ![A round, dog-bone shaped specimen](../images/illustrations/2-specimen.png) | ![The specimen placed in the thickness of the coupon, at a quarter of the thickness](../images/illustrations/3-sampling.png) |
|:---:|:---:|:---:|
| **1. The coupon** | **2. The specimen** | **3. The sampling** |

1. **The coupon**: the sample the customer sends, cut from their product.
2. **The specimen**: the part machined out of the coupon, then pulled until it breaks (the **tensile test**) or
   struck by a pendulum (the **impact test**). Its shape and dimensions are set by a standard.
3. **The sampling**: the place in the coupon where the specimen is cut. This is not the operator's choice: the
   standards dictate it.

## Why the location matters

The same coupon does not give the same result depending on where the specimen is taken. Two examples among
dozens:
- **manufacturing leaves a direction**: a plate passed between rolls (rolling) does not behave the same way lengthwise
  and crosswise;
- **cutting leaves a mark**: some cutting techniques, such as the torch, heat and alter the metal near the edge.

The standards account for this: they say in which direction to take the specimen, and which strip to remove before
machining it.

| ![Rolling: the plate passes under a roll](../images/illustrations/4-rolling.png) | ![Longitudinal: along the rolling direction](../images/illustrations/5-longitudinal.png) | ![Transverse: across the rolling direction](../images/illustrations/6-transverse.png) |
|:---:|:---:|:---:|
| **Rolling** | **Longitudinal** | **Transverse** |

| ![A cutting torch](../images/illustrations/7-torch.png) | ![The strip heated by the cut, to be removed before machining](../images/illustrations/8-torch-cut-edge.png) |
|:---:|:---:|
| **Torch cutting** | **The heated strip, to be removed** |

All of this is written in the standards. One still has to know which ones apply, in which edition, and in what order
to read them.

## Cutting is a one-way street

A destructive test destroys, by definition: that is normal, that is the job. But a specimen machined in the wrong
place, in the wrong direction or at the wrong size cannot be undone. The material is gone. What remains is to tell the
customer that a new coupon is needed, if one still exists, and that their delivery will have to wait.

Yet every coupon sets off a cascade of small decisions. Which product, which product standard, which test standard,
which edition? Which specimen shape, what size, given the thickness? At what depth, how far from the edges, in which
direction? Must a torch-cut edge be removed? Can the laboratory's machine hold this specimen? Did the customer ask for
something else, and are they entitled to? Put end to end, these decisions draw thousands of scenarios: the engine
counts 17,120 of them.

There is room for error, even for an expert. And an **accredited** laboratory, audited on its ability to apply the
standards to the letter, has no right to error: its report carries its signature, and the customer relies on it to
deliver.

The good news: this colossal task is **deterministic**. For the same coupon and the same request, the standards always
give the same answer, provided you read all of them, in the right order, without skipping a line. A machine does that
better than a person in a hurry, as long as the rules have been written down for it, one by one. That is the purpose
of this project.

## Where the project fits

In a laboratory, a request goes through several steps: receiving, translating the request into technical directions,
preparing the specimens, testing, reporting. The project isolates one link, the **technical translation**: going from
"here is my coupon and what I want" to "here is what to cut, where, and why".

![The laboratory's chain of operations, from request to report](../images/schemas/en/1-chaine-operations.gif)

**▶ [Open the interactive diagram](https://wealthfinpilot.github.io/Laboratory-Instructions-Management-System/diagrams/en/1-chaine-operations.html)**: hover over or select a step to see
what it receives and what it produces.

The middle row is the link the project automates; the dashed line is the physical path of the coupon. The coupon and
the information do not travel together: the coupon can arrive at any step up to the technical translation, and the
information trickles in.
