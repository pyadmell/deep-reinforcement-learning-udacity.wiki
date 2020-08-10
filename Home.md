Welcome to the deep-reinforcement-learning-udacity wiki!

## Deep-RL Tools

[PyTorch vs TensorFlow — spotting the difference](https://towardsdatascience.com/pytorch-vs-tensorflow-spotting-the-difference-25c75777377b)

## CNN

[ConvNets](http://cs231n.github.io/convolutional-networks/#conv)

[Visualizing ConvNets](https://s3.amazonaws.com/video.udacity-data.com/topher/2018/April/5adf876c_visualizing-conv-nets/visualizing-conv-nets.pdf)

[Guided Backprop Network Simplicity](https://s3.amazonaws.com/video.udacity-data.com/topher/2018/April/5adf8cd9_guided-backprop-network-simplicity/guided-backprop-network-simplicity.pdf)

## Deep-Q

[Learning to see and act](https://www.cs.swarthmore.edu/~meeden/cs63/s15/nature15a.pdf)

[DDPG: Continuous control with deep reinforcement learning](https://arxiv.org/abs/1509.02971)

[D4PG: Distributed Distributional Deterministic Policy Gradients](https://openreview.net/pdf?id=SyZipzbCb)

[DQN-NAF: Continuous Deep Q-Learning with Model-based Acceleration](https://arxiv.org/pdf/1603.00748.pdf)

[Deep Reinforcement Learning with Double Q-learning](https://arxiv.org/pdf/1511.06581.pdf)

### Issues and Solutions:

[Issues in Using Function Approximation for Reinforcement Learning](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.73.3097&rep=rep1&type=pdf)

[Neural fitted Q iteration–first experiences with a data efficient neural reinforcement learning method](http://ml.informatik.uni-freiburg.de/former/_media/publications/rieecml05.pdf)

[Human-level control through deep reinforcement learning](http://files.davidqiu.com//research/nature14236.pdf)

[Prioritized experienced replay](https://arxiv.org/pdf/1511.05952.pdf)

[Deep Reinforcement Learning with Double Q-learning](https://arxiv.org/pdf/1509.06461.pdf)

[Dueling Network Architectures for Deep Reinforcement Learning](https://arxiv.org/pdf/1511.06581.pdf)

[Asynchronous Methods for Deep Reinforcement Learning](https://arxiv.org/pdf/1602.01783.pdf)

[A Distributional Perspective on Reinforcement Learning](https://arxiv.org/pdf/1707.06887.pdf)

[Noisy Networks for Exploration](https://arxiv.org/pdf/1706.10295.pdf)

[Rainbow: Combining Improvements in Deep Reinforcement Learning](https://arxiv.org/pdf/1710.02298.pdf)

[Dynamic Frame skip Deep Q Network](https://arxiv.org/pdf/1605.05365.pdf)

## Policy Gradient

[Deep Reinforcement Learning: Pong from Pixels](http://karpathy.github.io/2016/05/31/rl/)

[Write an AI to win at Pong from scratch with Reinforcement Learning](https://medium.com/@dhruvp/how-to-write-a-neural-network-to-play-pong-from-scratch-956b57d4f6e0)

[Proximal Policy Optimization Algorithms](https://arxiv.org/pdf/1707.06347.pdf)

[Q-Prop: Sample-Efficient Policy Gradient with An Off-Policy Critic](https://arxiv.org/abs/1611.02247)

[High-Dimensional Continuous Control Using Generalized Advantage Estimation](https://arxiv.org/pdf/1506.02438.pdf)

## Multi Agent

[Multi Agent Actor Critic for Mixed Cooperative Competitive environments](https://papers.nips.cc/paper/7217-multi-agent-actor-critic-for-mixed-cooperative-competitive-environments.pdf)

## Benchmarking and Comparisons

[Benchmarking Deep Reinforcement Learning for Continuous Control](https://arxiv.org/pdf/1604.06778.pdf)

## Further studies

- [A (Long) Peek into Reinforcement Learning](https://lilianweng.github.io/lil-log/2018/02/19/a-long-peek-into-reinforcement-learning.html) briefly go over the field of Reinforcement Learning (RL), from fundamental concepts to classic algorithms [WARNING] This is a long read.
- [Policy Gradient Algorithms](https://lilianweng.github.io/lil-log/2018/04/08/policy-gradient-algorithms.html) looks deep into policy gradient, why it works, and many new policy gradient algorithms proposed in recent years: vanilla policy gradient, actor-critic, off-policy actor-critic, A3C, A2C, DPG, DDPG, D4PG, MADDPG, TRPO, PPO, ACER, ACTKR, and Soft AC.
- Experience Sampling
    - [Prioritised Experience Replay](https://arxiv.org/abs/1511.05952)
    - [Hindsight Experience Replay](https://arxiv.org/abs/1707.01495) OpenAI Blog covering [HER](https://blog.openai.com/ingredients-for-robotics-research/)

- Hyperparameter Search: There're mainly 2-3 most popular methods of doing hyperparameter search:
    - Random search: It's still sometime considered the king in hyperparameter search despite the performance of other methods. Knowing the minimum and maximum range for some parameter due to prior knowledge is always helpful in narrowing the range.
    - Hyperband: It's a bandit-based approach and I'd recommend reading this co-author's [blog](https://people.eecs.berkeley.edu/~kjamieson/hyperband.html)
    - Bayesian Optimisation Techniques: These are mostly covered in the above blog but are also available through frameworks (some also have HyperBand) like [Hyperopt](https://github.com/hyperopt/hyperopt) and [Ray-Tune](https://ray.readthedocs.io/en/latest/tune.html).
    - Also, [wiki](https://en.wikipedia.org/wiki/Hyperparameter_optimization) page for more types of optimization.

- [AI 4 ALL](http://montreal.ai/ai4all.pdf)


