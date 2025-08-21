# CS-370

**Briefly explain the work that you did on this project: What code were you given? What code did you create yourself?**
I was provided with a starter Jupyter Notebook that included the foundational components for the project. This included the maze environment, represented as a NumPy array, and two helper classes: TreasureMaze.py for handling the game's state and actions, and GameExperience.py for storing the agent's memory. The notebook also contained pre-written functions for visualizing the maze (show), defining the neural network architecture (build_model), and testing a trained agent (play_game). The core training function, qtrain, was provided as a skeleton with pseudocode comments outlining the required logic.

My primary task was to complete the implementation of the deep Q-learning algorithm within the qtrain function. Following the provided pseudocode, I wrote the main training loop. This involved initializing each game episode, implementing the epsilon-greedy strategy to balance exploration and exploitation, executing the agent's actions in the environment, storing the resulting experiences (state, action, reward, next state) in the memory buffer, and finally, training the neural network on a batch of these experiences after each game. This was the critical code that enabled the agent to learn from its actions.

**Connect your learning from throughout this course to the larger field of computer science:**


**What do computer scientists do and why does it matter?**


**How do I approach a problem as a computer scientist?**


**What are my ethical responsibilities to the end user and the organization?**
