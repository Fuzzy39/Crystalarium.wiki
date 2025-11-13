The Ternary ruleset allows the user to experiment with balanced ternary. light beams now come in two varieties: positive and negative, which are green and red, respectively. In addition to no beam being sent, this creates a three valued system.
There are 8 agents in the Ternary ruleset.


### 1. Stopper
<img width="267" height="247" alt="image" src="https://github.com/user-attachments/assets/c02fc7a3-799a-44a4-9296-22ec89efec5e" />

The stopper stops any incoming signal.

### 2. Increment
<img width="360" height="310" alt="image" src="https://github.com/user-attachments/assets/66f00462-0eef-4cab-8f93-087f41b7b796" />

The increment agent will take the signal on its input side and add 1 to it, overflowing to -1 if the signal was 1. The result is output to the opposite side. the other sides act as a stopper.

### 3. Decrement
<img width="281" height="241" alt="image" src="https://github.com/user-attachments/assets/2e90fa90-dccf-4093-8261-245b24971515" />

The decrement agent behaves similarly to the increment agent, but subtracts 1 from the incoming signal instead of adding it.

### 4. Mirror
<img width="210" height="200" alt="image" src="https://github.com/user-attachments/assets/667af3cf-4793-4c5f-9225-414b60eddb87" />

The mirror reflects any incoming signal 90 degrees based on its icon, like in the Crystalarium ruleset.

### 5. Prism
<img width="250" height="300" alt="image" src="https://github.com/user-attachments/assets/54d11776-33d5-470d-be50-3d11e5278786" />

The prism splits an incoming signal every other way, like in the Crystalarium ruleset. However, unlike the Crystalarium ruleset, if multiple signals are entering a prism, no matter their value, the prism will not output. 

### 6. Not gate
<img width="358" height="321" alt="image" src="https://github.com/user-attachments/assets/077d1d38-59b0-4a5a-8293-c3e5fa59c2c4" />

A not gate behaves similarly to the increment and decrement agents, but instead of incrementing or decrementing, it inverts the input. 0 is unchanged, but 1 becomes -1 and vice versa.

### 7. And Gate
<img width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/e7d81cfa-cda9-46bf-aafd-510bf539ded2" />

The and gate has two inputs and one output. The side opposite the output acts as a stopper. The and gate outputs the lowest of its two inputs. 

### 8. Or Gate

<img width="592" height="572" alt="image" src="https://github.com/user-attachments/assets/1eb2e4b4-7704-4228-a0d0-eb3121598930" />

The or gate is similar to the and gate, except it outputs the highest of its two outputs.