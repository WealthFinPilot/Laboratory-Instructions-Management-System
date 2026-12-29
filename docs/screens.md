# The application, screen by screen

*Français : [ecrans.md](ecrans.md). Back to the [README](../README.md).*

## The tool in use



The application runs in the browser, on the receiving desk tablet, in English or French. The screenshots follow a
fictitious mandate, that is, a customer order: three coupons (a plate, a tube, an H-beam) and four tensile tests. They
predate the impact test, which the engine now covers.

![Receiving: the shape of each coupon and the rebuilt shipment](../images/captures/1-receiving.jpeg)

**1. Receiving.** The operator describes what is in front of them, in the order they observe it: the shipment, then
each coupon (its shape, dimensions and material), then the tests requested. If the customer's request is complete,
the screen **checks** it; otherwise it **completes** it: the coupon answers what the customer did not say, and the
customer is only asked what the coupon cannot tell.

| ![Coupons: heat, material, dimensions and parameters of each coupon](../images/captures/2-coupons.jpeg) | ![Tests: for each coupon, the method, the number of specimens and their direction](../images/captures/3-tests.jpeg) |
|:---:|:---:|
| **2. Coupons** | **3. Tests** |

**2 and 3. Coupons and tests.** For each coupon: its heat (the production batch of the steel), its material, its
dimensions; then, for each test, the test standard, the number of specimens and their direction.

![Instruction: 3D view of the extraction, specimen check, extraction and machining plan, sources](../images/captures/4-instructions.jpeg)

**4. Instruction.** For each coupon × test pair, the engine gives its answer: a 3D view of the specimen inside the
coupon, its dimensioned sketch, the cutting and machining directions, and the clause of the standard behind each one.
It all goes to the workshop in a PDF report.

![Canva: a specimen refined by hand, without rerunning the mandate](../images/captures/5-canva.jpeg)

**Canva.** A screen to refine a single test by hand, without rerunning the whole mandate: the same engine decides,
and a correction made on a coupon carries over to all its tests, after confirmation.

![The application: from the receiving tablet to the workshop report](../images/schemas/en/3-reception.gif)

**▶ [Open the interactive diagram](https://wealthfinpilot.github.io/Laboratory-Instructions-Management-System/diagrams/en/3-reception.html)**: the four entry steps, what the server
computes at each one, and what is recorded.

## Sample output

[The instruction report for the fictitious mandate (PDF)](../exemples/Report-temoin-En.pdf), produced by the
application: what the workshop receives, for the mandate of the screenshots. At the top, the status of the mandate;
then, coupon by coupon, the specimen to prepare, its directions, dimensions and sources. It is in English, like the
screenshots (the application also writes it in French), and cites the standards without reproducing their figures.
