# Lean further in the joint step

The last step (`joint-step.js`) prices every unit of distance from the answer before at `AWAY`, scaled by how far
the path has moved against its pace, and then goes `LEAN` of the way towards the book it solves for. That price
keeps the book from leaning as far towards the three drift readings as they justify: cutting it to about a third
(0.000227 to 0.000064) and raising `LEAN` from 0.75 to 0.86 lets the answer take more of the book the readings
agree on, while the pace scaling still holds the mean distance inside the move budget.

Measured on the 32 public samples against head e161be0: Sharpe delta +0.63 (SE 0.12), book move 0.089 of the
0.10 limit, delta at doubled costs +0.19, turnover 1.03x, mean gross 0.77, positive on both 16-path halves
(+0.70/+0.55) and on all four 8-path quarters. The samples are in-sample.
