# Data Collection Guidelines

All photos in this dataset were taken by the author with a phone camera on indoor walls
of several buildings. This document describes the rules used while collecting and
cleaning the data.

## Classes

| Class | Folder | Description |
|---|---|---|
| Crack | `data/crack/` | The wall surface contains at least one visible crack, including thin hairline cracks. |
| No crack | `data/no_crack/` | The wall surface has no crack. |

Target: at least 100 photos per class, with both classes the same size.

## Shooting rules

1. **Only the wall surface in the frame.** No floor, ceiling, room corner, door frame
   or furniture. These create long straight lines that a model can confuse with cracks.
2. **Shoot close.** Hold the phone about 30–60 cm from the wall and roughly parallel
   to it, so that all four edges of the screen show wall.
3. **No flash, no blur.** Blurry or very dark photos are discarded.
4. **Several views of one crack are allowed.** A crack may be photographed from
   different angles and distances to increase the number of samples.
5. **Vary the conditions.** Different rooms, buildings, wall colours and lighting
   (daylight and lamp light).

## Hard negatives

The no-crack class must not contain only clean, empty walls. Otherwise the model can
learn a wrong rule such as "anything dark on the wall is a crack". The no-crack class
therefore deliberately includes walls with:

- peeling or blistered paint
- sockets, switches, pipes and cables
- stains and small marks
- two-tone paint borders
- rough plaster texture

## Cleaning

Every photo was checked by eye before being added. Photos were removed when:

- they were **duplicates** of photos already in the dataset (re-sent copies with a
  different resolution, found by comparing downscaled images), or
- they broke the shooting rules above (corner, ceiling edge, floor, blur).

Duplicates are especially important to remove: if the same photo ended up in both the
training and the test set, the results would look better than they really are.
