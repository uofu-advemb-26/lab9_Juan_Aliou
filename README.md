# Lab 09

Juan Ramirez, Aliou Tippett

## FSM

![Prelab FSM](prelab_fsm.png)

| State | Arms | Alarm | Trains |
|---|---|---|---|
| idle | up | off | none |
| warn_N / warn_S / warn_NS | up | on | N / S / both |
| closed_N / closed_S / closed_NS | down | on | N / S / both |
| clearing | up | on | none |

The timer starts when the alarm turns on and again when the arms go up in clearing. If a train approaches during clearing, the same elapsed lowers the arms.

## Invariants

| number | invariant |
|---|---|
| 16 | If a train is present, the alarm is on. |
| 17 | If the arms are down, the alarm is on. |
| 18 | If no train is present, the arms are not left down. |
| 19 | A depart on a track always comes after an approach on that track. |
| 20 | Only one train per track is between the sensors at a time. |
| 21 | A train takes more than 10 seconds to reach the road after the approach sensor, so it can't depart before the arms are down. |
| 22 | Elapsed only happens while the alarm is on and the arms are up. |
| 23 | Trains on each track only run in one direction. |

## Counter-example for the example FSM

The example FSM only has one closed state, so it can't tell if one train or two are in the crossing. It also ignores an approach if it isn't in idle.

Sequence: north_approach, south_approach, elapsed, north_depart

After north_depart it goes to departing and raises the arms, but the southbound train is still there. One more elapsed and it goes back to idle with the alarm off too. That breaks invariant 16 and is a safety hazard.

## State table

A number from 0 to 15 is the next state. A number from 16 up means that event can't happen in that state because it breaks that invariant.

| number | arms_down | alarm_on | northbound_present | southbound_present | north_approach | south_approach | north_depart | south_depart | elapsed | safety_hazard |
|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 6 | 5 | 19 | 19 | 22 |  |
| 1 | 0 | 0 | 0 | 1 | 7 | 20 | 19 | 21 | 22 | 16 |
| 2 | 0 | 0 | 1 | 0 | 20 | 7 | 21 | 19 | 22 | 16 |
| 3 | 0 | 0 | 1 | 1 | 20 | 20 | 21 | 21 | 22 | 16 |
| 4 | 0 | 1 | 0 | 0 | 6 | 5 | 19 | 19 | 0 |  |
| 5 | 0 | 1 | 0 | 1 | 7 | 20 | 19 | 21 | 13 |  |
| 6 | 0 | 1 | 1 | 0 | 20 | 7 | 21 | 19 | 14 |  |
| 7 | 0 | 1 | 1 | 1 | 20 | 20 | 21 | 21 | 15 |  |
| 8 | 1 | 0 | 0 | 0 | 14 | 13 | 19 | 19 | 22 | 17, 18 |
| 9 | 1 | 0 | 0 | 1 | 15 | 20 | 19 | 4 | 22 | 16, 17 |
| 10 | 1 | 0 | 1 | 0 | 20 | 15 | 4 | 19 | 22 | 16, 17 |
| 11 | 1 | 0 | 1 | 1 | 20 | 20 | 13 | 14 | 22 | 16, 17 |
| 12 | 1 | 1 | 0 | 0 | 14 | 13 | 19 | 19 | 22 | 18 |
| 13 | 1 | 1 | 0 | 1 | 15 | 20 | 19 | 4 | 22 |  |
| 14 | 1 | 1 | 1 | 0 | 20 | 15 | 4 | 19 | 22 |  |
| 15 | 1 | 1 | 1 | 1 | 20 | 20 | 13 | 14 | 22 |  |

## Proving it

Finding one bad sequence proves a model is unsafe, but proving it's safe means checking every event in every state. Our model is small enough to do that. Starting from state 0 and following every allowed event, the only states we can reach are 0, 4, 5, 6, 7, 13, 14 and 15, and none of them have a safety hazard. Every one of them can also get back to idle, so it never gets stuck with the arms down. States 1 to 3 and 8 to 12 are the hazard states, and there's no way to reach them.

## FSM from the table

![FSM from table](table_fsm.png)

Each state is labeled with its table number. We left off the events that can't happen and the states we can't reach.

Is it equivalent to the earlier FSMs? It's the same as our prelab FSM: idle is 0, clearing is 4, warn_S, warn_N and warn_NS are 5, 6 and 7, and closed_S, closed_N and closed_NS are 13, 14 and 15. It is not the same as the example FSM, because the example squeezes 5, 6 and 7 into one state and 13, 14 and 15 into another, which is why it fails the counter-example above.
