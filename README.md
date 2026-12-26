<img src="assets/amoshu121.svg" width="100%" alt="amoshu121 · Applied AI and software · Vision, language and financial data">

I build **machine learning tools** and **web apps**. My projects range from editing football footage and grading photos to testing how trading strategies respond to news.

<a href="https://event-lens-stocks.amoshu250.chatgpt.site/"><img src="assets/event-lens.svg" width="100%" alt="Open Event Lens, an interactive stock market research demo"></a>

**[Event Lens](https://github.com/amoshu121/event-lens)** puts SEC filings and news on a stock chart. Pick a price move, open the original source and compare the return with the sector.

[Live demo](https://event-lens-stocks.amoshu250.chatgpt.site/) · [Design decisions](https://github.com/amoshu121/event-lens/blob/main/docs/PRODUCT_BRIEF.md) · TypeScript · React

## More projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/amoshu121/lut-studio"><img src="assets/lut-studio.svg" width="100%" alt="LUT Studio"></a>
<p><strong><a href="https://github.com/amoshu121/lut-studio">LUT Studio</a></strong></p>
<p>Fit a color transform to a reference image and export a 3D LUT.</p>
<sub>PyTorch · ResNet</sub><br>
<a href="https://github.com/amoshu121/lut-studio/blob/main/modules/lut3d.py">Sampler</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/amoshu121/matchcut"><img src="assets/matchcut.svg" width="100%" alt="Matchcut"></a>
<p><strong><a href="https://github.com/amoshu121/matchcut">Matchcut</a></strong></p>
<p>Detect shots in football footage and cut overlapping clips into one reel.</p>
<sub>CLIP · FFmpeg</sub><br>
<a href="https://github.com/amoshu121/matchcut/blob/main/test_video.py">Video tests</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/amoshu121/course-tools"><img src="assets/course-tools.svg" width="100%" alt="Course Tools"></a>
<p><strong><a href="https://github.com/amoshu121/course-tools">Course Tools</a></strong></p>
<p>Search lesson notes and let Gemini choose when to request more context.</p>
<sub>Python · Gemini</sub><br>
<a href="https://github.com/amoshu121/course-tools/blob/main/backend/ai_generator.py">Tool calls</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/amoshu121/quant-replay"><img src="assets/quant-replay.svg" width="100%" alt="Quant Replay"></a>
<p><strong><a href="https://github.com/amoshu121/quant-replay">Quant Replay</a></strong></p>
<p>Replay news and prices to see when sentiment changes a simulated trade.</p>
<sub>Polars · FastAPI</sub><br>
<a href="https://github.com/amoshu121/quant-replay/blob/main/core/strategy.py">Strategy</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/amoshu121/credit-risk-lab"><img src="assets/credit-risk-lab.svg" width="100%" alt="Credit Risk Lab"></a>
<p><strong><a href="https://github.com/amoshu121/credit-risk-lab">Credit Risk Lab</a></strong></p>
<p>Compare eight classifiers and track feature drift on fictional credit records.</p>
<sub>scikit-learn · XGBoost</sub><br>
<a href="https://github.com/amoshu121/credit-risk-lab/blob/main/src/credit_risk_engine/model.py">Benchmark</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/amoshu121/default-distance"><img src="assets/default-distance.svg" width="100%" alt="Default Distance"></a>
<p><strong><a href="https://github.com/amoshu121/default-distance">Default Distance</a></strong></p>
<p>Estimate asset value by bisection and explore how volatility affects risk.</p>
<sub>Python · Numerics</sub><br>
<a href="https://github.com/amoshu121/default-distance/blob/main/dtd_service/model.py">Solver</a>
</td>
</tr>
</table>

### How I test my work

- **Model behavior** · [Check color interpolation and gradients](https://github.com/amoshu121/lut-studio/blob/main/test_lut.py) and [test tool calls with scripted responses](https://github.com/amoshu121/course-tools/blob/main/backend/tests/test_ai_generator.py).
- **Data quality** · [Test distribution shifts and monthly snapshots](https://github.com/amoshu121/credit-risk-lab/blob/main/test_pipeline.py) and [check that changing currency units preserves the result](https://github.com/amoshu121/default-distance/blob/main/test_model.py).
- **Application privacy** · [Keep service credentials out of saved backtests](https://github.com/amoshu121/quant-replay/blob/main/core/snapshots.py).
