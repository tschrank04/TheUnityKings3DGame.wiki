# Consumiverse
**Team:** The Unity Kings  

**Team Members:** Matthew Bojanowski, Maurice Hooks, Thomas Schrank  

---

## 1. Overview  

### Overall Game Concepts  

**Formal Elements**  
*Consumiverse* is a 3D single-player growth based action and exploration game inspired by *Tasty Planet* and *Katamari Damacy*. The player takes control of a small organism that has a singular instinct: to consume and grow. The game begins at a microscopic level, where the player starts as a blob of cellular goo feeding on bacteria and dust particles. As the creature consumes matter, it gains mass and volume, which in turn unlocks access to larger and more complex environments.

The player progresses through multiple worlds, from the cellular level to insect, animal, urban, planetary, and finally cosmic scale. Each scale transition introduces new environmental hazards and visual perspectives that reflect the creature’s growing dominance.  

- **Players:** Primarily single-player, with individual levels depending on the size.  
- **Objectives:** Grow by consuming smaller entities, reach the next size threshold, and complete each stage’s consumption goal.  
- **Rules:** The player can only consume objects that are smaller than themselves; colliding with larger entities causes a loss of mass.  
- **Procedures:** Movement and consumption are intuitive and physics-based. The player moves freely across the ground in 3D space and automatically consumes smaller objects upon contact.    
- **Boundaries:** Each stage has a contained world with mass threshold needed to progress to the next level.  

**Dramatic Elements**  
- **Challenge:** Players must survive and grow in hostile environments filled with hazards and predators. As the player’s scale increases, the characters vulnerability shifts from small and helpless to all powerful.  
- **Premise:** A mysterious cosmic organism is born from the smallest unit of matter. It has no purpose other than to consume and evolve, reflecting the natural progression of life and entropy.  
- **Story:** The game unfolds without explicit dialogue. Instead, players may discover hidden pieces of lore depicting the goo mysteriously coming from outer space.  
- **Tension and Release:** Each stage transitions from moments of vulnerability to overwhelming strength, capturing the sensation of unstoppable growth.  
- **Resolution:** Final level is completed having the blob consuming the entire planet.  

---

## 2. Game Genre and Related Games  

**Genre:** 3D Action / Growth Simulation

*Consumiverse* blends the intuitive satisfaction of perpetual growth games with the scale and immersion of modern 3D environments. It combines the pick-up-and-play accessibility of arcade games with the scope and wonder of sandbox exploration.

**Related Games:**  
- *Tasty Planet* (PlayFirst, 2005) – Introduced the core mechanic of consuming smaller entities to grow in size, presented in a 2D environment.  
- *Katamari Damacy* (Namco, 2004) – Popularized scale-based collection gameplay in 3D, with charming art.  
- *Spore* (Maxis, 2008) – Added an evolutionary dimension to gameplay, where player growth leads to new stages of existence.  

**Relation to Consumiverse:**  
*Consumiverse* expands on the foundation of these classics by integrating environmental storytelling, 3-dimensional ecosystems, and physics-driven interaction. The player’s journey through the game shows the perpetual change from molecular volume to shear colossal sizes.  

Each stage introduces unique gameplay elements:
- **Microbial Stage:** Precision movement and survival against currents and microbes.  
- **Insect Stage:** Fast-paced consumption in dense environments with predators.  
- **Urban Stage:** Physics-based chaos in a bustling city filled with moving vehicles and humans.  
- **Planetary Stage:** Consumption of natural landmarks, towns, and ecosystems.    

**Example Related Game Images:**  

![TastyPlanet](https://github.com/user-attachments/assets/9f16035e-1afd-4f6c-b9ff-7a91ef5993df)

*Figure 1: Tasty Planet – 2D consumption gameplay and scaling mechanic.*  


<img width="1200" height="675" alt="KatamariDamacy" src="https://github.com/user-attachments/assets/d91ea109-b62e-4429-a713-a1db447532e7" />

*Figure 2: Katamari Damacy – influence for 3D collection physics and humor.*  


![Spore](https://github.com/user-attachments/assets/e4edd8a0-f38f-48b1-8a71-47696ae8d6cc)

*Figure 3: Spore – evolutionary and stage-based design influence.*

---

## 3. Gameplay Features and Mechanics  

### Core Gameplay Loop  
1. **Move:** Explore freely in a 3D environment using smooth physics-based controls.  
2. **Consume:** Automatically absorb smaller entities that come into contact.  
3. **Grow:** Increase in size, which gradually unlocks new leveles and objectives.  
4. **Avoid:** Larger entities and environmental hazards must be avoided until the player is large enough to consume them.  
5. **Advance:** Reach mass thresholds to transition to larger-scale environments.  

### Environmental Design  
Each environment is styled around the player’s scale, providing visually distinct stages that grow in scope.  

- **Microbial World:** Microscopic particles, hazards include chemical clusters and protozoa.  
- **Insect World:** Grassland environment with predators such as ants or beetles.  
- **Urban World:** Streets, parks, vehicles, and humans.  
- **Planetary World:** Mountains, forests, oceans, and cities.  
- **Cosmic World:** Planets and asteroids.  

### Growth Mechanics  
Objects in the world have defined “mass values.” The player’s mass determines what can or cannot be consumed. Each time the player crosses a mass threshold, visual scale and perspective shift across levels. A real-time growth meter displays growth threshold tracks progress to the next phase. 

The sense of escalation is continuous — early levels may focus on precision, while later stages evoke a godlike feeling of unstoppable expansion.  

---

## 4. Interactions and Rules  

**Player Interactions**  
- **Environment:** Players can collide with or consume environmental objects.
- **Creatures:** Smaller creatures attempt to flee, while larger ones actively hunt or defend.  

**Player Limitations**  
- **Size Restrictions:** The player cannot consume objects larger than themselves until they surpass that object's size threshold.
- **Size Floor:** The players size cannot reduce below the starting size of the level.
- **Automatic Completion:** The player is unable to continue growing after the level threshold is reached, as the game ends instantaneously after reaching it.

**Rules of Interaction**  
1. Contact with smaller entities results in immediate absorption and mass gain.  
2. Collisions with larger entities trigger mass reduction.      

---

## 5. Objectives, Conflict, and Outcome  

**Objectives**  
- Consume enough material to reach the next scale stage.  
- Avoid object and creatures with larger mass causing loss of mass.
- Complete all in game levels 

**Conflict**  
- Avoid or overcome natural predators and large objects at every scale level.  
- Starting out, only smallest 1-2 objects of each level are at a consumable mass. Increase enough to achieve the ability to consume larger mass objects.

**Outcomes**  
- **Victory Condition:** Achieve the final mass, consuming the entire world.  
- **Failure Condition:** No fail condition, player will remain at starting mass until objects are consumed or level is exited.   

---

## 6. Menus and Interfaces  

### Main Menu  
- **Start Game:** Opens the level selection menu.  
- **Settings:** Opens settings menu.
- **Exit:** Closes the application

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/da0924c4-72a5-4b1b-819b-f90c72b4f220" />

*Figure 4: Concept layout for main menu interface.*

### In-Game HUD   

**HUD Elements Include:**  
- **Mass Indicator:** Displays current mass numerically and visually with a dynamic growth bar.  
- **Objective Tracker:** Lists the current level's consumption goals.  

<img width="462" height="239" alt="image" src="https://github.com/user-attachments/assets/327bb6ab-015b-4e6e-ba3f-ab2b2d404bd6" /> 

*Figure 5: Sample HUD layout at mid-scale level.*

### Pause Menu  
- **Resume**  
- **Restart Level**    
- **Settings**  
- **Exit Game**  

<img width="838" height="456" alt="image" src="https://github.com/user-attachments/assets/67bcc920-f831-4ff0-8d7f-16af4b596abd" />

### Settings Menu  
- **Sound effect toggle**
- **Music toggle** 

---

## 7. Technical Design 

**Game Engine:** Unity

**Primary Platform:** Windows PC

### Scene State Diagram:

<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/52bc03f0-8173-4c2f-b009-dfc2caf3a55b" />

### Object/Component Diagram:

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/10ee8e55-3366-49d0-9d9c-75c9f89151ba" />

### Object List:

<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/95216ad5-251b-4222-92a1-08ab31f80502" />

### Component List:

<img width="750" height="600" alt="image" src="https://github.com/user-attachments/assets/5fc1fa39-660c-449e-a451-efe53f252c54" />

### Component Flowcharts:

<img width="750" height="300" alt="image" src="https://github.com/user-attachments/assets/2ac2221c-3ae3-48a7-a78f-29220baceb67" />

---

<img width="750" height="300" alt="image" src="https://github.com/user-attachments/assets/326acdef-ae4a-415c-b533-a7d3b7c2deae" />

---

<img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/543c4fe8-f900-46b2-b67d-4370b101e027" />

---

## 8. Art List

### Visual Assets

| Asset Name | Description | Format | Concept |
|-------------|--------------|---------|----------|
| **Player Creature (Micro Stage)** | Small blob-like organism with soft body physics | `.fbx` | <img width="230" height="160" alt="image" src="https://github.com/user-attachments/assets/d2c912a2-07df-4c08-9b7e-8c613caa1277" /> |
| **Environment Props** | Includes trees, rocks, buildings, cars, and planetary terrain | `.fbx`, `.png` (textures) | <img width="130" height="100" alt="image" src="https://github.com/user-attachments/assets/fc8fd460-b0ba-48fa-82af-8a7a56e19f75" /> <img width="100" height="100" alt="image" src="https://github.com/user-attachments/assets/881dcdd9-22bc-4523-836d-5d5e5de6c5df" /> |

### Animated Sequences (for 3D Mesh)

1. **Absorb Animation:** The player expands briefly and “envelops” the object.  
2. **Damage Animation:** The creature recoils and emits a ripple.  
3. **Level Completion Animation:** A quick pulse animation and sound effect when size goal is reached.  

---

## 9. Audio Assets

### Sound Effects

| Sound Effect | Description | Format |
|---------------|-------------|---------|
| **Absorb Sound** | A liquid “gulp” effect played when consuming objects | `.wav` |
| **Growth Pulse** | Deep bass tone signaling size increase | `.wav` |
| **Damage Impact** | Sharp distortion sound when hit by larger objects | `.wav` |
| **Mass Pulse** | A cheer sound effect when completing a level | `.wav` |

### Music Asset

Two separate ambient electronic tracks played in the menus and in game, respectively - `.mp3`, looping capable

---

## 10. Schedule

| Week | Task Category | Task Description |
|-------|----------------|------------------|
| **Week 1** | **Team Setup** | Define roles, establish GitHub repository, set project structure |
| **Week 2** | **Programming** | Implement basic movement controls and camera system |
| **Week 3** | **Programming** | Create core absorption and collision detection system |
| **Week 4** | **Porgramming/Art** | Design UI and HUD layouts, add growth mechanic, mass scaling |
| **Week 5** | **Art** | Create assets for creatures and objects, conduct playtests of early build |
| **Week 6** | **Programming** | Implement animations, finalize visuals, debug core mechanics |
| **Week 7** | **Testing** | Full gameplay test, balance difficulty, debug |
| **Week 8** | **Final Delivery** | Finish debugging, finalize and package final build |

---

_Last modified: 10/23/2025_