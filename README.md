# CS-370

**Briefly explain the work that you did on this project: What code were you given? What code did you create yourself?**

I was provided with a starter Jupyter Notebook that included the foundational components for the project. This included the maze environment, represented as a NumPy array, and two helper classes: TreasureMaze.py for handling the game's state and actions, and GameExperience.py for storing the agent's memory. The notebook also contained pre-written functions for visualizing the maze (show), defining the neural network architecture (build_model), and testing a trained agent (play_game). The core training function, qtrain, was provided as a skeleton with pseudocode comments outlining the required logic.

My primary task was to complete the implementation of the deep Q-learning algorithm within the qtrain function. Following the provided pseudocode, I wrote the main training loop. This involved initializing each game episode, implementing the epsilon-greedy strategy to balance exploration and exploitation, executing the agent's actions in the environment, storing the resulting experiences (state, action, reward, next state) in the memory buffer, and finally, training the neural network on a batch of these experiences after each game. This was the critical code that enabled the agent to learn from its actions.

**Connect your learning from throughout this course to the larger field of computer science:**

**What do computer scientists do and why does it matter?**

Computer scientists design computational solutions to solve problems. This project demonstrates that this goes beyond simple programming; it involves designing an algorithm (deep Q-learning) and creating an abstraction (the agent and environment) to model a real-world challenge. This matters because computation allows us to solve problems at a scale and complexity that humans cannot. In this project, I taught a machine to learn an optimal path through thousands of trials, a task that would be tedious for a person and difficult to program with hard-coded rules. This same principle of using AI to find patterns and solutions is what powers everything from medical diagnoses to financial modeling.

**How do I approach a problem as a computer scientist?**

This project taught me to approach problems systematically:

**Decomposition:** I broke the main problem ("solve the maze") into smaller pieces: representing the maze, defining the agent's actions, creating a learning loop, and evaluating the result.

**Abstraction:** I used the provided TreasureMaze and GameExperience classes without needing to know every detail of their internal workings. I trusted their interfaces (.act(), .remember()) to handle the environmental logic and memory, allowing me to focus on the learning algorithm itself.

**Algorithm Design:** I selected and implemented the deep Q-learning algorithm, a step-by-step process for the agent to learn through reinforcement. This required understanding the flow of state, action, reward, and training.

**Implementation and Testing:** After writing the code for the qtrain function, I used the provided testing cells to run the model, evaluate its win rate, and visualize its performance, confirming that my solution worked.

**What are my ethical responsibilities to the end user and the organization?**

As a computer scientist, my ethical responsibilities are crucial. To the End User: My primary responsibility is to ensure the solution is reliable and safe. In this game, it means the agent performs as expected. If this were an AI for a self-driving car, the ethical stakes would be ensuring its pathfinding is safe for human life. There is also a responsibility for transparency; while deep learning models can be complex, I should be able to explain how the agent learns and why it makes its decisions at a high level. To the Organization: I have a responsibility to write robust and maintainable code. This ensures that others can understand, build upon, or fix my work in the future. Furthermore, I am accountable for the performance and impact of my code. If the agent failed to learn, it would be my responsibility to debug the algorithm and ensure it meets its objectives.
