---
layout: project
title: Lightweight Pedestrian Truss Bridge
description: Design of a 12 m aluminum Pratt truss footbridge with a minimum factor of safety of 2.05 and a midspan deflection of 13.3 mm.
technologies:
  - Statics
  - Method of Joints
  - Euler Buckling
  - Unit-Load Method
featured: true
image: /assets/images/truss-notes-6.jpg
imagealt: Hand-drawn, color-coded dimensioned drawing of a six-panel Pratt truss, 12 m long and 2.5 m high
---

## Summary

A 6-panel aluminum Pratt truss, 12 m long and 2.5 m high. The bridge has two identical trusses, and each carries 15 kN of the 30 kN load. Total bridge mass is 51.1 kg, the minimum factor of safety is 2.05 (with self-weight), and the midspan deflection is 13.3 mm.

| Result | Value | Requirement |
|---|---|---|
| Span / height | 12 m / 2.5 m | 12 m / 2.0 to 3.0 m |
| Minimum factor of safety (with self-weight) | 2.05 | 2.0 |
| Midspan deflection | 13.3 mm | 25 mm |
| Total bridge mass (two trusses) | 51.1 kg | minimize |

## Design Choices

**Why a Pratt truss.** I chose the Pratt truss because it keeps the long diagonal members in tension, so they can be thinner. The members in compression are the top chord, the two end posts (AH and LG), and the short verticals CI and EK, and these are easier to protect from buckling. This was my starting point, and I compared materials later.

**Why the deck is on the bottom chord.** The bottom chord runs the full 12 m, while the top chord only covers 8 m. Putting the deck on the bottom means no load has to be carried by the slanted end posts, so the weight goes straight into the bottom chord.

**Why aluminum.** I chose aluminum because it was much lighter than steel. The aluminum design is 51.1 kg for the bridge and the steel version was 76.3 kg, about 33% lighter. Both passed every check and both stayed well under the 25 mm deflection limit (13.3 mm for aluminum and 10.2 mm for steel), so weight was what decided it.

**What controlled the design.** AH and LG had the lowest factor of safety (2.05) because they are the longest compression members at 3.2 m, so they are the most likely to buckle. Making sure they were big enough was a big part of the design. The bottom chord members CD and DE were almost as tight (2.06), but they are limited by yield in tension.

## Final Design

![Final dimensioned drawing, color-coded by tube size]({{ '/assets/images/truss-notes-6.jpg' | relative_url }})

## Recommendation

I recommend the 6-panel aluminum Pratt truss shown above. It has a total mass of 51.1 kg, a minimum factor of safety of 2.05, and a midspan deflection of 13.3 mm, so it meets every requirement. The margins on the end posts and the bottom chord are small, so a real build would use a larger safety margin. Next time I would test other panel counts, such as 4 and 8, to see which one gives the lightest bridge.

## Hand Calculations

Click any page to see it full size.

<div style="display:flex; flex-wrap:wrap; gap:12px;">
  <a href="{{ '/assets/images/truss-notes-1.jpg' | relative_url }}"><img src="{{ '/assets/images/truss-notes-1.jpg' | relative_url }}" alt="Notebook page 1: truss type, geometry, loads, and free-body diagrams" style="width:220px;"></a>
  <a href="{{ '/assets/images/truss-notes-2.jpg' | relative_url }}"><img src="{{ '/assets/images/truss-notes-2.jpg' | relative_url }}" alt="Notebook page 2: method of joints and minimum member sizes" style="width:220px;"></a>
  <a href="{{ '/assets/images/truss-notes-3.jpg' | relative_url }}"><img src="{{ '/assets/images/truss-notes-3.jpg' | relative_url }}" alt="Notebook page 3: buckling check, tube selection, and self-weight" style="width:220px;"></a>
  <a href="{{ '/assets/images/truss-notes-4.jpg' | relative_url }}"><img src="{{ '/assets/images/truss-notes-4.jpg' | relative_url }}" alt="Notebook page 4: deflection by the unit-load method" style="width:220px;"></a>
  <a href="{{ '/assets/images/truss-notes-5.jpg' | relative_url }}"><img src="{{ '/assets/images/truss-notes-5.jpg' | relative_url }}" alt="Notebook page 5: factors of safety with self-weight" style="width:220px;"></a>
</div>

1. Truss type, geometry, loads, and free-body diagrams
2. Method of joints and minimum member sizes
3. Buckling check, tube selection, and self-weight
4. Deflection with the unit-load method
5. Factors of safety with self-weight