# Ooze Preventions System

Since version 0.35 the firmware supports an ooze prevention system. The basic idea behind this is to retract the filament a bit after the last print move and push it back befor the next print move. During the travel between these moves, the ooze is not fast enough to flow outside. This method equals opsMode=1 and is well known by users of Skeinforge and other slicing software. In fact, it mimics the same behaviour, which is why it is called the classic mode.

## Fast mode

Fast mode differs a bit from this behaviour. For the following explaination, a retract distance of 3mm is assumed, which is a good value to start. In classic mode, the printhead waits, until the full distance is pushed back. In fast mode, we can set this to a value between 0 and 100% of the retract distance. After thsi distance is retracted, the printhead starts moving, while we still continue until our full retraction is reached.
The next difference is the pushing back. In classic mode, the printer starts pushing the filament back, after it reaches the next print position. In fast mode, the look ahead algorithm detects a change from travel to print. It will start the push back during this move, so that it is nearly finished when the printer reaches the next print position. This reduces the waiting time a second time. 
An optimization, that is done in both modes, is the minDistance optimization. If the travel move is shorter than minDistance, no retraction is done at all. This is needful during infill, if the angle between infill and perimeter needs a short travel move. Disabling retraction for this case has no side effect on print quality. The trick is to find a value, that only catches these moves and no moves between different print areas.
