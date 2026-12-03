<div align="center">

<a href="https://nanboli.github.io/notebank-page/">
  <img src="./assets/notebank-wordmark.svg" alt="NoteBank" width="420">
</a>

<p>
  <a href="https://nanboli.github.io/notebank-page/">
    <img src="https://img.shields.io/badge/🌐%20Project%20Page-Visit-4c6ef5?style=for-the-badge" alt="Project page">
  </a>
  <a href="https://arxiv.org/abs/2610.15715">
    <img src="https://img.shields.io/badge/📄%20Paper-arXiv-b31b1b?style=for-the-badge" alt="Paper on arXiv">
  </a>
  <!-- <a href="https://github.com/NanboLi/NoteBank">
    <img src="https://img.shields.io/badge/💻%20Code-Coming%20Soon-6c757d?style=for-the-badge" alt="Code coming soon">
  </a> -->
</p>

</div>


**Does a fixed-size recurrent state mean a short memory?** With **NoteBank**, a (hybrid-) linear attention models can handle million-token context efficiently. *No further training needed, just plug-and-play!*


---  

<p align="center">
  <img src="./assets/NoteBank_headline.png" alt="Retrieval at 16 million tokens. On six RULER retrieval tasks, NoteBank raises the mean score of Gated DeltaNet 1.3B from 1.4 to 69.0 out of 100 without additional training." width="88%">
</p>

## 📈 NoteBank + Qwen3.5-9B

<p align="center">
  <strong>Stronger long-context QA performance, without changing the model weights.</strong>
</p>

<table align="center">
  <thead>
    <tr>
      <th>Benchmark</th>
      <th>Plain</th>
      <th>+ NoteBank</th>
      <th>Gain</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>LongBench v2</strong></td>
      <td>46.1</td>
      <td><strong>49.3</strong></td>
      <td><strong>+3.2 pp</strong></td>
    </tr>
    <tr>
      <td><strong>MemoryAgentBench</strong></td>
      <td>55.7</td>
      <td><strong>56.8</strong></td>
      <td><strong>+1.1 pp</strong></td>
    </tr>
  </tbody>
</table>

<p align="center">
  <sub>Scores (%) · Qwen3.5-9B · LongBench v2 · MemoryAgentBench </sub>
</p>


## 🚧 Status

The code release is **coming soon...** after the peer-review decision.


## Reference
<div class="citation"><div class="figure-top"></div><pre id="bibtex">@article{nanbo2026history,
  title={History Replays Itself: Unleashing Long-Context Capability in Linear Attention},
  author={Nanbo, Li and Laakom, Firas and Zhang, Yilan and Pi{\k{e}}kos, Piotr and Chen, Yimeng and Wang, Liangyu and Xu, Yifan and Ostaszewski, Mateusz and Guo, Dandan and Wang, Wenyi and others},
  journal={arXiv preprint arXiv:2610.15715},
  year={2026}
}</pre>
