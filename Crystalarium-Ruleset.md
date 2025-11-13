As of Version 9.3, Crystalarium comes with three built-in rulesets. Rulesets tell Crystalarium how the simulation should behave and what placeable blocks, called agents, are available. 

# Crystalarium Ruleset

The Crystalarium Ruleset is the default in crystalarium. It comes with 6 agents.

### 1. Stopper
<img width="235" height="215" alt="image" src="https://github.com/user-attachments/assets/f62b0989-861e-4619-a25d-7b255b6cc531" />

The stopper stops any incoming beams. 

### 2. Emitter
<img width="265" height="303" alt="image" src="https://github.com/user-attachments/assets/78bca61d-eecc-48c0-a553-6f530d5d4765" />

The emitter sends a emits from its pointy side. All other sides act as a stopper.

### 3. Prism
<img width="300" height="225" alt="image" src="https://github.com/user-attachments/assets/9847ac3b-6b26-474b-b889-4062e4579b8e" />

If a prism receives a beam from a given side, it will emit a beam on all other sides.  

### 4. Mirror
<img width="200" height="240" alt="image" src="https://github.com/user-attachments/assets/598d560a-8671-454f-a3d3-0c2de91d7a11" />

A mirror will reflect a beam 90 degrees on as suggested by its icon. Both sides of a mirror are able to reflect and are independent.

### 5. Luminal Gate

<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/fcae9024-598b-4212-8ebd-f7cab36ed821" />


The Luminal Gate is how logic is implemented in the Crystalarium ruleset. It acts as a valve. Beams traveling either direction are passed through the center channel (the line) of the luminal gate if exactly one of its other sides are receiving a beam.

### 6. Channel
<img width="250" height="200" alt="image" src="https://github.com/user-attachments/assets/13a66f80-9595-44cd-be93-1dee09064984" />

Channels allow signals to pass through on one axis, but block them on the other. They can be used to delay a signal traveling in a straight line.