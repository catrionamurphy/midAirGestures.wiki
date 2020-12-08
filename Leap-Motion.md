## Euan Freeman - Gesture Recognition Guide
A leap motion is a sensor-based system which means there is a stream of continuous data. 
### Finite State Machines
* describes a system in terms of its States & the Transitions between states
* Different States of Leap motion
1. NoHands: no hands are detected by leap motion
2. Hand: one or more hands detected
3. FingersOpen: five fingers are extended

***

Any time a ‘new’ gesture is recognised, compare current time to the previous time. If that is less than a certain threshold (e.g., 300ms), ignore it. Having a ‘cooldown’ like that can help deal with repeated recognition.