# DeckBot
**Type:** Card Dealing Robot

**Status:** Completed

**Technologies Used:** VEX Robotics Parts (Structure, Sensors, Motors, Electronics), 3D Printing (Card Holders), C++
 
## Project Overview
DeckBot is a compact 3-in-1 robot that shuffles, sorts, and deals cards, specifically for UNO. 

It is mainly made of VEX parts, but also includes some 3D-printed parts for its various card-holding bins. 

DeckBot aims to remove the hassle of shuffling, dealing, and sorting UNO cards by providing an automated solution. 

This was our final design project for our first term of Mechatronics Engineering at the University of Waterloo.

## Demo Video

## Key Features
- Shuffling
  - Top two card holders alternate dispensing cards to mix them up into the main dispenser
- Dealing
  - Robot rotates and dispenses an equal amount of cards in equally spaced piles
- Sorting
  - Colour sensor reads each card, then rotates and dispenses into the according pile
- Pickup 52
  - Continually rotates and dispenses cards everywhere until stopped
- User Controlled Variables
  - Amount of players
  - Amount of cards

## Main Challanges Overcome
- Stable Base
  - Built so that the top always had many points of contact, reducing load on the the main shaft
- Dispensing 1 card consisently 
  - Ended up repurposing shuffle wheel to double in helping to dispense
  - Redesigns of Card holders
  - Rubber Bands added for a more consistent grip on cards
  - Lots of Testing
- 3D Printing Issues
  - Using University of Waterloo's Rapid Prototyping Center (RPC) for the first time
    - Prints were interrupted (SD Card taken out mid-print 😢)
    - Had to plan around RPC operating hours
  - Using adjustable (interference fit) modular front faces for card holders
    - Able to test before melting it in place
    - Cheaper and easier to reprint than entire container

## Project Takeaways
#### Highlights
- Compact Design
- Consistent Dealing
  - One Card was dispensed ~80% of the time
- Sorting
  - Worked perfectly when sensor reading was correct
- Teamwork
  - All design ideas were well considered, and the best were combined into the final design.
  - Tasks were well divided, improving efficiency
  - Communication was constant, everyone was always on the same page
  - In important stages, everyone particpated
    - 3D printing Process (first time for many of us)
    - Writing a software function
    - Creating an initial design
  
#### Drawbacks
- Shuffling
  - Cards often get stuck as they lose contact with the wheel bedfore fully dispesning
  - A possible solution is reprinting the top card holders to more closely match the main one
  - Lower priority goal, wasn't enough time to troubleshoot issues
- Color Sensing
  - The color sensor often detected blue cards as yellow, likely because of the sensors light reflecting off the card
- Dispening Imprefections
   - Roughly 20% of the time 2 or 0 Cards would dispense at a time instead of 1

## Photos
### Final System
<img width="480" height="270" alt="1797717801152" src="https://github.com/user-attachments/assets/fd5d8bcf-77fa-4ee0-a76c-c5f120907ebc" />
<img width="480" height="360" alt="1797717800672" src="https://github.com/user-attachments/assets/ad116b41-5d6d-4461-b656-d1de5dc83516" />
<img width="480" height="360" alt="1797717801445" src="https://github.com/user-attachments/assets/5fe2e7d5-58ea-4403-bcfc-1818927f446c" />
<img width="450" height="600" alt="1797717798519" src="https://github.com/user-attachments/assets/c3ab24b2-606c-491a-8a73-a26a2ac96768" />

### User Interface
<img width="480" height="360" alt="1797717799382" src="https://github.com/user-attachments/assets/150010e2-a9c5-4fcc-af39-874088c8b113" />

### 3D Prints

### Process
#### Early Stages
<img width="300" height="400" alt="1797717798365" src="https://github.com/user-attachments/assets/5d6079cf-55d9-4fc3-8a2e-7a80d9aba8e9" />

#### Inital Designs
<img width="350" height="400" alt="1797717795065" src="https://github.com/user-attachments/assets/33980d58-8499-4600-a504-b40d53eaffce" />

