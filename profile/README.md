<p align="center">
  <a href="https://RUA-RSI.github.io"><img src="https://raw.githubusercontent.com/RUA-RSI/.github/main/profile/banner.png" width="100%" alt="RUA-RSI: robot-use agents that build worlds to recursively improve themselves"></a>
</p>

<p align="center">
  <a href="https://RUA-RSI.github.io"><b>Project page</b></a> &nbsp;|&nbsp; <a href="https://RUA-RSI.github.io/assets/RUA-RSI.pdf"><b>Paper</b></a> &nbsp;|&nbsp; <a href="https://github.com/RUA-RSI/RUA-RSI"><b>Code</b></a> &nbsp;|&nbsp; <a href="https://yunbeizhang.github.io/RUA-RSI/"><b>Blog</b></a>
</p>

<p align="center">
  Yunbei Zhang<sup>1*†</sup> &nbsp; Janet Wang<sup>1*</sup> &nbsp; Yue Yang<sup>2</sup> &nbsp; Peilin Meng<sup>3</sup> &nbsp; Yunhao Luo<sup>3</sup> &nbsp; Jihun Hamm<sup>1</sup> &nbsp; Nuno Vasconcelos<sup>4</sup> &nbsp; Yijiang Li<sup>4†</sup><br>
  <sup>1</sup>Tulane &nbsp; <sup>2</sup>UNC &nbsp; <sup>3</sup>UMich &nbsp; <sup>4</sup>UCSD &nbsp;&nbsp;&nbsp; <sup>*</sup>Equal contribution &nbsp; <sup>†</sup>Co-corresponding authors
</p>

A robot-use agent (RUA) is a coding agent that looks through a robot's cameras and writes the code that moves it. RUA-RSI
lets such an agent rehearse before it acts. From the first camera frames the agent builds a physics simulation of the
scene, runs the task there again and again, and writes what it learns into a harness of steps, checks, repairs and tested
skills. A new agent then follows the harness on the real robot.

On 640 held-out simulation scenes, RUA-RSI raises Claude Opus 5.5 from 63.3% to 79.7%, and to 83.6% when rehearsal starts
from a Meta Harness. On a Franka arm it succeeds in 10 of 10 trials.

<p align="center">
  <a href="https://RUA-RSI.github.io"><img src="https://raw.githubusercontent.com/RUA-RSI/RUA-RSI/main/assets/teaser.jpg" width="100%" alt="How RUA-RSI works"></a>
</p>

| Repository | What is in it |
| --- | --- |
| [RUA-RSI](https://github.com/RUA-RSI/RUA-RSI) | The code, the prompts, the scene sets, the Meta Harnesses and the tasks of both physical robots |
| [RUA-RSI.github.io](https://github.com/RUA-RSI/RUA-RSI.github.io) | The project page, with videos of the agents' worlds and the real robots |

```bash
sudo apt install bubblewrap                             # the agents' sandbox
git clone https://github.com/RUA-RSI/RUA-RSI.git
bash RUA-RSI/scripts/setup_env.sh /path/to/workdir      # a venv with LIBERO and this package
source /path/to/workdir/rua_rsi_env.sh
rua-rsi run --suite libero_object --task 0 --mode rsi --backend claude   # one scene, with Claude Code
```
