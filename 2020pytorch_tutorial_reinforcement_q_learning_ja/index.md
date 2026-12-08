---
title: 強化学習 (DQN) チュートリアル from PyTorch Tutorial
author: 浅川 伸一
layout: default
---
<link href="../css/asamarkdown.css" rel="stylesheet">

# 強化学習 (DQN) チュートリアル<!--# Reinforcement Learning (DQN) Tutorial-->

- Author: [Adam Paszke](https://github.com/apaszke)

このチュートリアルでは，PyTorchを使って，[OpenAI Gym](https://gym.openai.com/)のCartPole-v0 課題で Deep Q Learning (DQN) エージェントを学習する方法を紹介する。
<!-- This tutorial shows how to use PyTorch to train a Deep Q Learning (DQN) agent on the CartPole-v0 task from the [OpenAI Gym](https://gym.openai.com/). -->

- 課題<!--Task-->

動作主は，カートに取り付けられたポールが直立を保つように，カートを左右に動かす 2 つの行為のどちらかを決定しなければならない。
様々なアルゴリズムと視覚化された公式リーダーボードは [Gym website](https://gym.openai.com/envs/CartPole-v0) で見ることができる。
<!-- The agent has to decide between two actions - moving the cart left or right - so that the pole attached to it stays upright.
You can find an official leaderboard with various algorithms and visualizations at the [Gym website](https://gym.openai.com/envs/CartPole-v0). -->

<img src="https://pytorch.org/tutorials/_images/cartpole.gif"><!-- ![cartpole](https://pytorch.org/tutorials/_images/cartpole.gif) -->

動作主が環境の現在の状態を観察し，行為を選択すると，環境は新しい状態に **遷移** し，行為の結果を示す報酬も返す。
この課題では，報酬はタイムステップが増加するごとに+1され，ポールが大きく倒れるか，カートが中心から 2.4 単位以上離れると環境は終了する。
つまり，より成績の高いシナリオはより長い時間実行され，より大きな報酬が蓄積される。
<!-- As the agent observes the current state of the environment and chooses an action, the environment *transitions* to a new state, and also returns a reward that indicates the consequences of the action.
In this task, rewards are +1 for every incremental timestep and the environment terminates if the pole falls over too far or the cart moves more then 2.4 units away from center.
This means better performing scenarios will run for longer duration, accumulating larger return. -->

CartPole 課題は，動作主への入力が環境の状態（位置，速度など）を表す 4 つの実数値になるように設計されている。
しかし，ニューラルネットワークは純粋に情景を見るだけで課題を解くことができるので，カートを中心とした画面のパッチを入力として使うことにする。
このため，公式リーダーボードの結果と直接比較することはできない。
残念ながら，すべてのフレームをレンダリングしなければならないので，訓練のスピードが落ちる。
<!-- The CartPole task is designed so that the inputs to the agent are 4 real values representing the environment state (position, velocity, etc.).
However, neural networks can solve the task purely by looking at the scene, so we'll use a patch of the screen centered on the cart as an input.
Because of this, our results aren\'t directly comparable to the ones from the official leaderboard - our task is much harder.
Unfortunately this does slow down the training, because we have to render all the frames. -->

厳密に言えば，現在のスクリーンパッチと前のスクリーンパッチの差分として状態を表示する。
これにより，エージェントは 1 つの画像からポールの速度を考慮することができる。
<!-- Strictly speaking, we will present the state as the difference between the current screen patch and the previous one.
This will allow the agent to take the velocity of the pole into account from one image. -->

- パッケージ<!--Packages-->

まず，必要なパッケージをインポートする。まず，環境として [gym](https://gym.openai.com/docs) が必要である
<!-- First, let\'s import needed packages. Firstly, we need [gym](https://gym.openai.com/docs) for the environment (Install using -->

```bash
pip install gym
```
また，PyTorchの以下も使用する：<!-- We'll also use the following from PyTorch: -->

- neural networks (`torch.nn`)
- optimization (`torch.optim`)
- automatic differentiation (`torch.autograd`)
- utilities for vision tasks (`torchvision` - [a separate package](https://github.com/pytorch/vision)).

```python
import gym
import math
import random
import numpy as np
import matplotlib
import matplotlib.pyplot as plt
from collections import namedtuple
from itertools import count
from PIL import Image

import torch
import torch.nn as nn
import torch.optim as optim
import torch.nn.functional as F
import torchvision.transforms as T


env = gym.make('CartPole-v0').unwrapped

# set up matplotlib
is_ipython = 'inline' in matplotlib.get_backend()
if is_ipython:
    from IPython import display

plt.ion()

# if gpu is to be used
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
```

## 再生記憶<!-- ## Replay Memory-->

DQN の訓練には経験再生記憶を使用する。
これは動作主が観察した遷移を保存し，このデータを後で再利用することを可能にする。
このメモリからランダムにサンプリングすることで，バッチを構成する遷移を decorrelated する。
これにより，DQN の学習手順が大幅に安定し，改善されることが示されている。
<!-- We'll be using experience replay memory for training our DQN.
It stores the transitions that the agent observes, allowing us to reuse this data later.
By sampling from it randomly, the transitions that build up a batch are decorrelated.
It has been shown that this greatly stabilizes and improves the DQN training procedure. -->

そのためには，2 つのクラスが必要になる：<!--For this, we're going to need two classses: -->

- `Transition` : 環境の 1 つの遷移を表す名前付きタプル。
基本的に (状態，行為) の対を (next_state, reward) の結果に写像する。
- `ReplayMemory`: 最近観察された遷移を保持する境界サイズの周期的バッファ。また `.sample()` メソッドを実装しており，学習用の遷移をランダムに選択することができる。

<!-- - `Transition` - a named tuple representing a single transition in our environment.
It essentially maps (state, action) pairs to their (next_state, reward) result, with the state being the screen difference image as described later on.
- `ReplayMemory` - a cyclic buffer of bounded size that holds the transitions observed recently. It also implements a `.sample()` method for selecting a random batch of transitions for training. -->

```python
Transition = namedtuple('Transition',
                        ('state', 'action', 'next_state', 'reward'))


class ReplayMemory(object):

    def __init__(self, capacity):
        self.capacity = capacity
        self.memory = []
        self.position = 0

    def push(self, *args):
        """Saves a transition."""
        if len(self.memory) < self.capacity:
            self.memory.append(None)
        self.memory[self.position] = Transition(*args)
        self.position = (self.position + 1) % self.capacity

    def sample(self, batch_size):
        return random.sample(self.memory, batch_size)

    def __len__(self):
        return len(self.memory)
```

では，モデルを定義しよう。
その前に，DQN とは何かを簡単に復習しておこう。
<!-- Now, let's define our model.
But first, let quickly recap what a DQN is. -->

## DQN アルゴリズム<!-- ## DQN algorithm-->

我々の環境は決定論的であるため，ここで示される方程式もすべて，単純化のために決定論的に定式化されている。強化学習の文献では，環境の確率的遷移に対する期待値も含まれている。
<!--Our environment is deterministic, so all equations presented here are also formulated deterministically for the sake of simplicity.
In the reinforcement learning literature, they would also contain expectations over stochastic transitions in the environment. -->

我々の目標は，割引累積報酬 $R_{t_0}=\sum_{t=t_0}^{\infty}\gamma^{t-t_0}r_t$ を最大化しようとする方針を訓練することである。ここで，$R_{t_0}$ は **報酬** とも呼ばれる。割引 $\gamma$ は，合計が収束することを保証する $0$ から $1$ の間の定数である必要がある。これにより，動作主にとって不確実な遠い未来からの報酬は，かなり確信で​​きる近い将来の報酬よりも重要ではなくなる。
<!-- Our aim will be to train a policy that tries to maximize the discounted, cumulative reward $R_{t_0} = \sum_{t=t_0}^{\infty} \gamma^{t - t_0} r_t$, where $R_{t_0}$ is also known as the *return*. The discount, $\gamma$, should be a constant between $0$ and $1$ that ensures the sum converges.
It makes rewards from the uncertain far future less important for our agent than the ones in the near future that it can be fairly confident about. -->

Q 学習の背後にある基本的な考え方は，与えられた状態で行為を実行した場合の報酬が何であるかを示す関数 $Q^{\star}: \text{State} \times \text{Action} \rightarrow \mathbb{R}$ があれば，報酬を最大化する方針を簡単に構築できるというものである。
<!-- The main idea behind Q-learning is that if we had a function $Q^*: \text{State} \times \text{Action} \rightarrow \mathbb{R}$, that could tell us what our return would be, if we were to take an action in a given state, then we could easily construct a policy that maximizes our rewards: -->

$$
\pi^*(s) = \arg\!\max_a \ Q^{\star}(s, a)
$$

しかし，我々は世界のすべてを知っているわけではないので，$Q^{\star}$ にアクセスすることはできない。しかし，ニューラルネットワークは普遍的な関数近似器なので，単純にニューラルネットワークを作成し，$Q^*$ に似るように訓練することができる。
<!-- However, we don\'t know everything about the world, so we don't have access to $Q^*$.
But, since neural networks are universal function approximators, we can simply create one and train it to resemble $Q^*$. -->

訓練更新規則には，ある方針のすべての $Q$ 関数が Bellmann 方程式に従うという事実を使う：
<!-- For our training update rule, we\\\'ll use a fact that every $Q$ function for some policy obeys the Bellman equation: -->
$$
Q^{\pi}(s, a) = r + \gamma Q^{\pi}(s', \pi(s'))
$$

等号の両辺の差は，時間差誤差，$delta$ と呼ばれる：<!-- The difference between the two sides of the equality is known as the temporal difference error, $\delta$: -->
$$
\delta = Q(s, a) - (r + \gamma \max_a Q(s', a))
$$

この誤差を最小限に抑えるために，[Huber 損失](https://en.wikipedia.org/wiki/Huber_loss) を使用する。Huber 損失は，誤差が小さい場合は平均二乗誤差のように機能するが，誤差が大きい場合は平均絶対誤差のように機能する。
これにより，$Q$ の推定値に非常にノイズが多い場合に外れ値に対してより堅牢になる。これを，再生記憶からサンプリングされた一連の遷移 $B$ に対して計算する。
<!-- To minimise this error, we will use the [Huber loss](https://en.wikipedia.org/wiki/Huber_loss).
The Huber loss acts like the mean squared error when the error is small, but like the mean absolute error when the error is large - this makes it more robust to outliers when the estimates of $Q$ are very noisy.
We calculate this over a batch of transitions, $B$, sampled from the replay memory: -->

$$
\mathcal{L} = \frac{1}{|B|}\sum_{(s, a, s', r) \ \in \ B} \mathcal{L}(\delta)
$$

$$\begin{aligned}
\text{where} \quad \mathcal{L}(\delta) = \begin{cases}
  \frac{1}{2}{\delta^2}  & \text{for } |\delta| \le 1, \\
  |\delta| - \frac{1}{2} & \text{otherwise.}
\end{cases}
\end{aligned}$$

### Q-network

我々のモデルは，現在の画面パッチと以前の画面パッチの差を取り込む畳み込みニューラルネットワークになる。このモデルには，$Q(s, \mathrm{left})$ と $Q(s, \mathrm{right})$ (ここで，$s$ はネットワークへの入力) を表す 2 つの出力がある。実際には，ネットワークは，現在の入力を前提として，各行為を実行することの **期待報酬** を予測しようとしている。
<!-- Our model will be a convolutional neural network that takes in the difference between the current and previous screen patches.
It has two outputs, representing $Q(s, \mathrm{left})$ and $Q(s, \mathrm{right})$ (where $s$ is the input to the network).
In effect, the network is trying to predict the *expected return* of taking each action given the current input. -->

```python
class DQN(nn.Module):

    def __init__(self, h, w, outputs):
        super(DQN, self).__init__()
        self.conv1 = nn.Conv2d(3, 16, kernel_size=5, stride=2)
        self.bn1 = nn.BatchNorm2d(16)
        self.conv2 = nn.Conv2d(16, 32, kernel_size=5, stride=2)
        self.bn2 = nn.BatchNorm2d(32)
        self.conv3 = nn.Conv2d(32, 32, kernel_size=5, stride=2)
        self.bn3 = nn.BatchNorm2d(32)

        # Number of Linear input connections depends on output of conv2d layers
        # and therefore the input image size, so compute it.
        def conv2d_size_out(size, kernel_size = 5, stride = 2):
            return (size - (kernel_size - 1) - 1) // stride  + 1
        convw = conv2d_size_out(conv2d_size_out(conv2d_size_out(w)))
        convh = conv2d_size_out(conv2d_size_out(conv2d_size_out(h)))
        linear_input_size = convw * convh * 32
        self.head = nn.Linear(linear_input_size, outputs)

    # Called with either one element to determine next action, or a batch
    # during optimization. Returns tensor([[left0exp,right0exp]...]).
    def forward(self, x):
        x = F.relu(self.bn1(self.conv1(x)))
        x = F.relu(self.bn2(self.conv2(x)))
        x = F.relu(self.bn3(self.conv3(x)))
        return self.head(x.view(x.size(0), -1))
```

### 入力抽出<!-- ### Input extraction-->

以下のコードは，環境からレンダリングされた画像を抽出して処理するためのユーティリティである。これは `torchvision` パッケージを使用しており，画像変換を簡単に行うことができる。セルを実行すると，抽出したパッチの例が表示される。
<!--The code below are utilities for extracting and processing rendered images from the environment.
It uses the `torchvision` package, which makes it easy to compose image transforms.
Once you run the cell it will display an example patch that it extracted. -->

```python
resize = T.Compose([T.ToPILImage(),
                    T.Resize(40, interpolation=Image.CUBIC),
                    T.ToTensor()])


def get_cart_location(screen_width):
    world_width = env.x_threshold * 2
    scale = screen_width / world_width
    return int(env.state[0] * scale + screen_width / 2.0)  # MIDDLE OF CART

def get_screen():
    # Returned screen requested by gym is 400x600x3, but is sometimes larger
    # such as 800x1200x3. Transpose it into torch order (CHW).
    screen = env.render(mode='rgb_array').transpose((2, 0, 1))
    # Cart is in the lower half, so strip off the top and bottom of the screen
    _, screen_height, screen_width = screen.shape
    screen = screen[:, int(screen_height*0.4):int(screen_height * 0.8)]
    view_width = int(screen_width * 0.6)
    cart_location = get_cart_location(screen_width)
    if cart_location < view_width // 2:
        slice_range = slice(view_width)
    elif cart_location > (screen_width - view_width // 2):
        slice_range = slice(-view_width, None)
    else:
        slice_range = slice(cart_location - view_width // 2,
                            cart_location + view_width // 2)
    # Strip off the edges, so that we have a square image centered on a cart
    screen = screen[:, :, slice_range]
    # Convert to float, rescale, convert to torch tensor
    # (this doesn't require a copy)
    screen = np.ascontiguousarray(screen, dtype=np.float32) / 255
    screen = torch.from_numpy(screen)
    # Resize, and add a batch dimension (BCHW)
    return resize(screen).unsqueeze(0).to(device)


env.reset()
plt.figure()
plt.imshow(get_screen().cpu().squeeze(0).permute(1, 2, 0).numpy(),
           interpolation='none')
plt.title('Example extracted screen')
plt.show()
```

## 訓練<!--Training-->

### ハイパーパラメータとユーティリティ<!-- ### Hyperparameters and utilities-->

このセルはモデルとオプティマイザをインスタンス化し、いくつかのユーティリティを定義する：<!-- This cell instantiates our model and its optimizer, and defines some utilities: -->

- `select_action` :  ε-貪欲な方針に従って行為を選択する。
簡単に言うと、行為の選択にモデルを使うこともあれば、一様にサンプリングすることもある。
ランダムな行為を選択する確率は `EPS_START` から始まり、`EPS_END` に向かって指数関数的に減衰する。
`EPS_DECAY` は減衰の速度を制御する。
- `plot_durations` - エピソードの継続時間をプロットするためのヘルパーであり、直近の 100 エピソードの平均値（公式の評価で使用される指標）とともにプロットされる。
プロットはメインの訓練ループを含むセルの下に表示され、各エピソードの後に更新される。

<!-- - `select_action` - will select an action accordingly to an epsilon greedy policy.
Simply put, we'll sometimes use our model for choosing the action, and sometimes we'll just sample one uniformly.
The probability of choosing a random action will start at `EPS_START` and will decay exponentially towards `EPS_END`.
`EPS_DECAY` controls the rate of the decay.
- `plot_durations` - a helper for plotting the durations of episodes, along with an average over the last 100 episodes (the measure used in the official evaluations).
The plot will be underneath the cell containing the main training loop, and will update after every episode. -->

```python
BATCH_SIZE = 128
GAMMA = 0.999
EPS_START = 0.9
EPS_END = 0.05
EPS_DECAY = 200
TARGET_UPDATE = 10

# Get screen size so that we can initialize layers correctly based on shape
# returned from AI gym. Typical dimensions at this point are close to 3x40x90
# which is the result of a clamped and down-scaled render buffer in get_screen()
init_screen = get_screen()
_, _, screen_height, screen_width = init_screen.shape

# Get number of actions from gym action space
n_actions = env.action_space.n

policy_net = DQN(screen_height, screen_width, n_actions).to(device)
target_net = DQN(screen_height, screen_width, n_actions).to(device)
target_net.load_state_dict(policy_net.state_dict())
target_net.eval()

optimizer = optim.RMSprop(policy_net.parameters())
memory = ReplayMemory(10000)


steps_done = 0


def select_action(state):
    global steps_done
    sample = random.random()
    eps_threshold = EPS_END + (EPS_START - EPS_END) * \
        math.exp(-1. * steps_done / EPS_DECAY)
    steps_done += 1
    if sample > eps_threshold:
        with torch.no_grad():
            # t.max(1) will return largest column value of each row.
            # second column on max result is index of where max element was
            # found, so we pick action with the larger expected reward.
            return policy_net(state).max(1)[1].view(1, 1)
    else:
        return torch.tensor([[random.randrange(n_actions)]], device=device, dtype=torch.long)


episode_durations = []


def plot_durations():
    plt.figure(2)
    plt.clf()
    durations_t = torch.tensor(episode_durations, dtype=torch.float)
    plt.title('Training...')
    plt.xlabel('Episode')
    plt.ylabel('Duration')
    plt.plot(durations_t.numpy())
    # Take 100 episode averages and plot them too
    if len(durations_t) >= 100:
        means = durations_t.unfold(0, 100, 1).mean(1).view(-1)
        means = torch.cat((torch.zeros(99), means))
        plt.plot(means.numpy())

    plt.pause(0.001)  # pause a bit so that plots are updated
    if is_ipython:
        display.clear_output(wait=True)
        display.display(plt.gcf())
```

### 訓練ループ<!-- ### Training loop-->

最後に、モデルを訓練するコードである。
<!-- Finally, the code for training our model. -->

ここで、最適化の 1 ステップを実行する `optimize_model`  関数を見つけることができる。
最初にバッチをサンプリングし、全てのテンソルを 1 つに連結し、 $Q(s_t, a_t)$ と $V(s_{t+1})=max_a Q(s_{t+1}, a)$ を計算し、それらを組み合わせて損失を計算する。
定義により $s$ が終端状態であれば $V(s) = 0$ とする。
$V(s_{t+1})$ を計算するためにターゲットネットワークも使う。
ターゲット・ネットワークは、その重みがほとんど凍結されたままであるが、方針ネットワークの重みで時々更新される。
これは通常決まったステップ数であるが、ここでは簡単のためにエピソードとする。
<!--Here, you can find an `optimize_model` function that performs a single step of the optimization.
It first samples a batch, concatenates all the tensors into a single one, computes $Q(s_t, a_t)$ and $V(s_{t+1})=\max_a Q(s_{t+1}, a)$, and combines them into our loss.
By defition we set $V(s) = 0$ if $s$ is a terminal state. We also use a target network to compute $V(s_{t+1})$ for added stability.
The target network has its weights kept frozen most of the time, but is updated with the policy network\'s weights every so often.
This is usually a set number of steps but we shall use episodes for simplicity. -->

```python
def optimize_model():
    if len(memory) < BATCH_SIZE:
        return
    transitions = memory.sample(BATCH_SIZE)
    # Transpose the batch (see https://stackoverflow.com/a/19343/3343043 for
    # detailed explanation). This converts batch-array of Transitions
    # to Transition of batch-arrays.
    batch = Transition(*zip(*transitions))

    # Compute a mask of non-final states and concatenate the batch elements
    # (a final state would've been the one after which simulation ended)
    non_final_mask = torch.tensor(tuple(map(lambda s: s is not None,
                                          batch.next_state)), device=device, dtype=torch.bool)
    non_final_next_states = torch.cat([s for s in batch.next_state
                                                if s is not None])
    state_batch = torch.cat(batch.state)
    action_batch = torch.cat(batch.action)
    reward_batch = torch.cat(batch.reward)

    # Compute Q(s_t, a) - the model computes Q(s_t), then we select the
    # columns of actions taken. These are the actions which would've been taken
    # for each batch state according to policy_net
    state_action_values = policy_net(state_batch).gather(1, action_batch)

    # Compute V(s_{t+1}) for all next states.
    # Expected values of actions for non_final_next_states are computed based
    # on the "older" target_net; selecting their best reward with max(1)[0].
    # This is merged based on the mask, such that we'll have either the expected
    # state value or 0 in case the state was final.
    next_state_values = torch.zeros(BATCH_SIZE, device=device)
    next_state_values[non_final_mask] = target_net(non_final_next_states).max(1)[0].detach()
    # Compute the expected Q values
    expected_state_action_values = (next_state_values * GAMMA) + reward_batch

    # Compute Huber loss
    loss = F.smooth_l1_loss(state_action_values, expected_state_action_values.unsqueeze(1))

    # Optimize the model
    optimizer.zero_grad()
    loss.backward()
    for param in policy_net.parameters():
        param.grad.data.clamp_(-1, 1)
    optimizer.step()
```

以下にメインの訓練ループを示す。最初に環境をリセットし、「状態」テンソルを初期化する。
そして、行為をサンプリングし、実行し、次の画面と報酬（常に 1）を観察し、モデルを最適化する。
エピソードが終了したら（モデルが失敗したら）、ループを再開する。
<!-- Below, you can find the main training loop. At the beginning we reset the environment and initialize the `state` Tensor.
Then, we sample an action, execute it, observe the next screen and the reward (always 1), and optimize our model once. When the episode ends (our model fails), we restart the loop.-->

以下では、[num_episodes] を小さく設定している。
このノートブックをダウンロードし、もっと多くのエピソードを実行する必要がある。
<!--Below, \[num_episodes\] is set small.
You should download the notebook and run lot more epsiodes, such as 300+ for meaningful duration improvements. -->

```python
num_episodes = 50
for i_episode in range(num_episodes):
    # Initialize the environment and state
    env.reset()
    last_screen = get_screen()
    current_screen = get_screen()
    state = current_screen - last_screen
    for t in count():
        # Select and perform an action
        action = select_action(state)
        _, reward, done, _ = env.step(action.item())
        reward = torch.tensor([reward], device=device)

        # Observe new state
        last_screen = current_screen
        current_screen = get_screen()
        if not done:
            next_state = current_screen - last_screen
        else:
            next_state = None

        # Store the transition in memory
        memory.push(state, action, next_state, reward)

        # Move to the next state
        state = next_state

        # Perform one step of the optimization (on the target network)
        optimize_model()
        if done:
            episode_durations.append(t + 1)
            plot_durations()
            break
    # Update the target network, copying all weights and biases in DQN
    if i_episode % TARGET_UPDATE == 0:
        target_net.load_state_dict(policy_net.state_dict())

print('Complete')
env.render()
env.close()
plt.ioff()
plt.show()
```

以下は、全体的なデータの流れを示した図である。
<!-- Here is the diagram that illustrates the overall resulting data flow. -->

![](https://pytorch.org/tutorials/_images/reinforcement_learning_diagram.jpg)

行動はランダムに、あるいは方針に基づいて選択され、Gym 環境から次のステップのサンプルを取得する。
その結果を再生記憶に記録し、反復ごとに最適化ステップを実行する。
最適化では、再生記憶からランダムなバッチを選び、新しい方針の訓練を行う。
古い target_net もまた、期待 Q 値を計算するために最適化で使用される。
<!-- Actions are chosen either randomly or based on a policy, getting the next step sample from the gym environment.
We record the results in the replay memory and also run optimization step on every iteration.
Optimization picks a random batch from the replay memory to do training of the new policy.
"Older" target_net is also used in optimization to compute the expected Q values; it is updated occasionally to keep it current. -->

