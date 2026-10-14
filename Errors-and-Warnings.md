A failing feature never breaks the whole model: later features keep building from the last good state, and the timeline marks the problem.

**Messages are written for people**, for example:

- "A 50 mm fillet radius is too large for these edges. The largest that fits is about 9.8 mm." with a one-click **[Use 9.8 mm]** button. Whittle searches for the largest working value.
- "A 4 mm wall is too thick for this body. About 2.1 mm fits." with **[Use 2.1 mm]**.
- "The head diameter must be larger than the hole." with **[Use 9 mm]**.
- "The cut doesn't touch any body. Try flipping its direction."
- "Hole 2 is off the body, so nothing was drilled there."
- "A hole touches its outline in two places, which would split the shape in two."
- "Some edges moved after an upstream change. Please check the selection."
- "This shape's position comes from parameters, so it can't be dragged."

**States:**

| State | Meaning |
|---|---|
| OK | Built normally |
| Warning | Built, but worth checking |
| Waiting | The feature needs input (e.g. "Click the edges you want to soften"); not an error |
| Error | Couldn't build; the message says why |
