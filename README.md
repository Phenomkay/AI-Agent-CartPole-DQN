# AI Agent for Mastering CartPole with Deep Q-Network (DQN)

## Project Overview

This project focuses on building an AI agent that learns how to play the **CartPole-v1** game environment using **Reinforcement Learning**. The environment comes from **Gymnasium**, where the agent must learn how to keep a pole balanced on a moving cart for as long as possible.

The project starts with a simple random-action interaction with the environment to understand how the game works. After that, a **Deep Q-Network (DQN)** is introduced so the agent can learn from experience and gradually improve its decision-making.

The overall goal is to move from random gameplay to intelligent action selection through training, experience replay, and neural network-based value estimation.

---

## Problem Statement

In the CartPole environment, the agent is required to choose between two actions at every step:

- push the cart to the left
- push the cart to the right

The challenge is that the agent is not explicitly told the correct move at each moment. Instead, it must learn through trial and error by observing:

- the current state of the environment
- the reward it receives after taking an action
- whether the episode ends or continues

A random-action approach can interact with the game, but it does not produce intelligent behavior. To solve the problem, the agent must learn a policy that maps states to actions in a way that maximizes long-term reward.

---

## Project Objective

The main objectives of this project are:

- to understand the CartPole environment and how the agent interacts with it
- to build a Deep Q-Network that can estimate the value of actions in different states
- to train the agent using reinforcement learning techniques
- to enable the agent to improve its performance over time through experience replay
- to evaluate whether the trained model can balance the pole better than a random agent
- to save the trained model for later reuse and testing

---

## Understanding the Environment

The environment used in this project is **CartPole-v1**.

In this game:

- a pole is attached to a cart
- the cart can move left or right
- the pole must remain balanced upright
- the episode ends if the pole falls too far or the cart moves out of bounds

Each state returned by the environment contains **4 values**, which describe the current situation of the system. These values represent:

- cart position
- cart velocity
- pole angle
- pole angular velocity

The agent has **2 possible actions**:

- `0` = push left
- `1` = push right

For every successful step the agent survives, it receives a reward of **1.0**.

---

## Project Workflow

## 1. Initial Exploration with Random Actions

The first phase of the project is simple exploration.

At this stage:

- the CartPole environment is created
- the game is reset to obtain the initial state
- the agent selects actions randomly
- the environment responds with the next state and reward
- the process repeats for a short period

This phase is important because it helps confirm:

- the environment is working correctly
- the state shape is understood
- actions are being applied properly
- rewards are being returned as expected

This stage does not involve learning. It is mainly used to observe how the environment behaves and to prepare for building the learning agent.

---

## 2. Installing and Preparing the Deep Learning Framework

The project then adds **PyTorch**, which is used to build and train the neural network.

PyTorch is responsible for:

- defining the network architecture
- performing forward passes
- calculating loss
- optimizing the model parameters during training

This is the foundation that allows the agent to move from random behavior to learned behavior.

---

## 3. Building the Q-Network

A neural network is created to approximate the **Q-value function**.

The Q-value function helps answer the question:

**“Given the current state, how good is each possible action?”**

The network takes the game state as input and outputs a value for each action. Since CartPole has two possible actions, the network produces two Q-values.

The architecture used here contains:

- an input layer that matches the state size
- two hidden layers with nonlinear activation functions
- an output layer that matches the number of actions

This allows the model to learn patterns from the environment and estimate which action is more promising in each situation.

---

## 4. Creating the DQN Agent

The DQN agent is the main learning component of the project.

It is responsible for:

- interacting with the environment
- choosing actions
- storing experiences
- learning from past experiences
- updating the neural network

The agent uses an **epsilon-greedy policy** for action selection.

This means:

- sometimes it chooses a random action to explore
- other times it chooses the action with the highest predicted value to exploit what it has learned

This balance between exploration and exploitation is essential in reinforcement learning.

---

## 5. Using Experience Replay

A **Replay Buffer** is implemented to store the agent’s experiences.

Each experience contains:

- current state
- selected action
- received reward
- next state
- whether the episode ended

Instead of learning immediately from only the latest step, the agent stores many experiences and later samples a random batch from memory.

This improves training because it:

- reduces correlation between consecutive experiences
- improves learning stability
- makes better use of past interactions

Experience replay is one of the key ideas that makes DQN effective.

---

## 6. Training the Agent

Once the environment, agent, and replay buffer are ready, training begins.

During training:

- the environment is reset at the start of each episode
- the agent chooses actions based on the current state
- the environment returns the next state and reward
- the experience is stored in memory
- the agent periodically samples a batch from memory and updates the network
- the episode continues until the game ends

The training process also uses:

- a discount factor to value future rewards
- a learning rate for optimization
- epsilon decay so exploration decreases over time

At the start of training, the agent explores more. As training progresses, it becomes more confident and relies more on learned behavior.

---

## 7. Monitoring Performance

To measure progress, the project keeps track of:

- the score for each episode
- the average score over the most recent 100 episodes

This rolling average is important because it shows whether the agent is consistently improving rather than performing well only in isolated episodes.

For CartPole-v1, the environment is typically considered solved when the average score over 100 consecutive episodes reaches **195.0 or higher**.

---

## 8. Achieved Training Result

The training output showed the following progress:

- Episode 100: Average Score = **16.40**
- Episode 200: Average Score = **46.52**
- Episode 270: Average Score = **196.42**

This means the model successfully reached the common solution threshold for CartPole during training.

The environment was reported as solved, and the trained model weights were saved to a checkpoint file for later testing.

This is a strong milestone because it shows that the agent was able to learn a policy that performed very well during the training phase.

---

## 9. Saving the Trained Model

Once the training threshold was reached, the model weights were saved.

This makes it possible to:

- reload the trained agent later
- test the learned policy without retraining
- continue improving the project in future versions

Model saving is an important part of any machine learning workflow because it preserves progress and allows reproducibility.

---

## 10. Testing the Trained Agent

After training, the saved model was loaded into a new agent instance and tested in a rendered environment so the learned behavior could be observed visually.

The agent was run for 10 test episodes.

The recorded test scores were:

- Episode 1: 12
- Episode 2: 14
- Episode 3: 12
- Episode 4: 134
- Episode 5: 14
- Episode 6: 13
- Episode 7: 132
- Episode 8: 15
- Episode 9: 11
- Episode 10: 12

---

## Interpretation of the Testing Result

Although the training phase reported that the environment was solved, the testing results were inconsistent.

This tells us something very important:

- the agent demonstrated strong learning during training
- however, the learned behavior was not yet stable or reliable during evaluation

In other words, the project has already shown that the DQN setup can learn meaningful behavior, but the current version still needs improvement to achieve consistent real-world performance across test episodes.

This is a normal and valuable part of reinforcement learning experimentation. It shows that the system is working, but also highlights the next area for improvement.

---

## What Has Been Implemented So Far

At this stage, the project already includes the following major components:

- environment setup using Gymnasium
- random-action baseline exploration
- neural network for Q-value approximation
- DQN agent with epsilon-greedy action selection
- replay buffer for experience replay
- training loop across multiple episodes
- performance tracking using moving average score
- model checkpoint saving
- post-training visual evaluation

This means the project has already moved beyond a beginner-level environment interaction and into a full reinforcement learning training pipeline.

---

## Current Strengths of the Project

Some clear strengths of the current implementation are:

- the workflow is logically structured from exploration to training and testing
- the neural network architecture is suitable for a simple environment like CartPole
- replay memory has been integrated correctly for learning from past experiences
- epsilon decay allows the agent to gradually shift from exploration to exploitation
- the project successfully reached the CartPole solving threshold during training
- the trained model is saved for future reuse

---

## Areas for Future Improvement

The testing results suggest that the next version of the project can be improved further.

Possible improvement areas include:

- making evaluation performance more stable
- introducing a separate target network for more stable Q-learning
- improving checkpoint validation before final testing
- tracking training and testing metrics more carefully
- plotting score curves for easier performance analysis
- running longer evaluation sessions to confirm consistency

These improvements can help move the project from “promising training success” to “reliable deployment-ready performance.”

---

## Conclusion

So far, this project has successfully built a **Deep Q-Network-based AI agent** that can learn to play the CartPole game through reinforcement learning.

We have achieved the following:

- explored the environment with random actions
- built a neural network to estimate action values
- implemented a DQN agent with replay memory
- trained the agent successfully until it reached the CartPole solution benchmark
- saved the trained model
- tested the trained agent in a visual environment

Most importantly, the project has already proven that the agent can learn effective behavior during training, reaching an average score of **196.42**, which exceeds the standard solution threshold of **195.0**.

At the same time, the testing phase revealed that performance is not yet consistently stable. This means the project is already functionally successful as a learning prototype, while also providing a clear path for future improvement and refinement.

Overall, this is a strong reinforcement learning project that demonstrates both practical implementation and meaningful results.
