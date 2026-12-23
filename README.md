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
[![Watch the video](https://img.youtube.com/vi/1-4p9YdshgI/hqdefault.jpg)](https://www.youtube.com/embed/1-4p9YdshgI)

## Key Features
- Shuffling
  - Top two card holders alternate dispensing cards to mix them up into the main dispenser
- Dealing
  - Robot rotates and dispenses an equal amount of cards into equally spaced piles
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
  - Ended up repurposing shuffle wheel to also help to dispense from the main holder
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
- Following project timeline
  - Planning and prioritizing tasks
  - Meeting the deadlines for various deliverables
  - Presenting ideas and progress multiple times, both formally and informally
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
<img width="504" height="378" alt="IMG_9217" src="https://github.com/user-attachments/assets/d24a2dc0-b765-4ea3-9e46-531a020bcb0c" />

### User Interface
<img width="480" height="360" alt="1797717799382" src="https://github.com/user-attachments/assets/150010e2-a9c5-4fcc-af39-874088c8b113" />
<img width="504" height="378" alt="IMG_9188" src="https://github.com/user-attachments/assets/cb758b35-2c28-42c2-b5b8-8fdad72f40c9" />
<img width="504" height="378" alt="IMG_9197" src="https://github.com/user-attachments/assets/c33482c2-7ddc-4ce8-8d8e-b5f090cf7de9" />


### 3D Prints
<img width="504" height="378" alt="IMG_9226" src="https://github.com/user-attachments/assets/7901fe96-62f6-4a77-8606-81c2b6b0e9fd" />
<img width="378" height="504" alt="IMG_9221" src="https://github.com/user-attachments/assets/e66c6da6-3fe2-49f1-a74d-2ed51c0e166a" />

### Process
#### Early Stages
<img width="300" height="400" alt="1797717798365" src="https://github.com/user-attachments/assets/5d6079cf-55d9-4fc3-8a2e-7a80d9aba8e9" />
<img width="504" height="378" alt="IMG_9135" src="https://github.com/user-attachments/assets/f2f4483f-ab89-404e-8544-781cac45f5f4" />
<img width="311" height="285" alt="unnamed" src="https://github.com/user-attachments/assets/148953f2-b668-4f75-aef4-d0285704630e" />

#### Inital Designs
<img width="350" height="400" alt="1797717795065" src="https://github.com/user-attachments/assets/33980d58-8499-4600-a504-b40d53eaffce" />
<img width="352" height="387" alt="2" src="https://github.com/user-attachments/assets/a3dfb7b4-e8ee-4e10-9de9-6a4c9149fa9d" />
<img width="512" height="384" alt="unnamed (2)" src="https://github.com/user-attachments/assets/89bea60b-f4d5-419f-884c-05410d069275" />
<img width="384" height="512" alt="unnamed (1)" src="https://github.com/user-attachments/assets/45004257-61d8-49b7-b424-165ccb6c1ced" />
<img width="342" height="303" alt="unnamed" src="https://github.com/user-attachments/assets/d960f216-71c7-4d5d-a7c7-91c65990ff11" />

