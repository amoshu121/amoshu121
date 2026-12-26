<img src="assets/amoshu121.svg" width="100%" alt="amoshu121 · Applied AI and software · Vision, language and financial data">

I build **machine learning tools and web apps** for image editing, sports video and financial research. Select a screenshot to open the demo or a project name to read the code.

## Computer vision

<table>
<tr>
<td width="50%" valign="top">
<a href="https://amoshu121.github.io/lut-studio/"><img src="assets/lut-studio.png" width="100%" alt="Split preview of a mountain photo with the Ember grade"></a>
<p><strong><a href="https://github.com/amoshu121/lut-studio">LUT Studio</a></strong></p>
<p>Grade a photo locally, compare it with the original and export a 3D lookup table.</p>
<sub>PyTorch · SciPy · Canvas</sub><br>
<a href="https://amoshu121.github.io/lut-studio/">Try a photo</a> · <a href="https://github.com/amoshu121/lut-studio/blob/main/calibrate.py">LUT fitting</a>
</td>
<td width="50%" valign="top">
<a href="https://amoshu121.github.io/matchcut/"><img src="assets/matchcut.png" width="100%" alt="Ranked shot candidates on a football timeline"></a>
<p><strong><a href="https://github.com/amoshu121/matchcut">Matchcut</a></strong></p>
<p>Review likely shots and goals, adjust clip length and turn an edit list into a reel.</p>
<sub>SoccerNet · CLIP · FFmpeg</sub><br>
<a href="https://amoshu121.github.io/matchcut/">Review cuts</a> · <a href="https://github.com/amoshu121/matchcut#held-out-results">Evaluation</a>
</td>
</tr>
</table>

## Market research

<table>
<tr>
<td width="50%"><a href="https://event-lens-stocks.amoshu250.chatgpt.site/"><img src="assets/event-lens.png" width="100%" alt="Event Lens showing news and filings on an AAPL chart"></a></td>
<td width="50%">
<p><strong><a href="https://github.com/amoshu121/event-lens">Event Lens</a></strong></p>
<p>Select a move on a stock chart, inspect the original filing or headline and compare returns with a sector benchmark.</p>
<sub>TypeScript · React · Cloudflare Workers</sub><br>
<a href="https://event-lens-stocks.amoshu250.chatgpt.site/">Explore a ticker</a> · <a href="https://github.com/amoshu121/event-lens/blob/main/docs/PRODUCT_BRIEF.md">Design decisions</a>
</td>
</tr>
</table>

## Language tools and financial models

<table>
<tr>
<td width="50%" valign="top">
<a href="https://amoshu121.github.io/course-tools/"><img src="assets/course-tools.png" width="100%" alt="Lesson search with a source passage"></a>
<p><strong><a href="https://github.com/amoshu121/course-tools">Course Tools</a></strong></p>
<p>Search lesson notes by keyword or let Gemini request another passage from Python.</p>
<sub>Python · Gemini</sub><br>
<a href="https://amoshu121.github.io/course-tools/">Search notes</a> · <a href="https://github.com/amoshu121/course-tools/blob/main/backend/ai_generator.py">Tool calls</a>
</td>
<td width="50%" valign="top">
<a href="https://amoshu121.github.io/quant-replay/"><img src="assets/quant-replay.png" width="100%" alt="Backtest with six simulated fills"></a>
<p><strong><a href="https://github.com/amoshu121/quant-replay">Quant Replay</a></strong></p>
<p>Change the weight of news sentiment and compare trades across five synthetic backtests.</p>
<sub>Polars · FastAPI</sub><br>
<a href="https://amoshu121.github.io/quant-replay/">Replay trades</a> · <a href="https://github.com/amoshu121/quant-replay/blob/main/core/strategy.py">Strategy</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://amoshu121.github.io/credit-risk-lab/"><img src="assets/credit-risk-lab.png" width="100%" alt="Rankings of eight classifiers"></a>
<p><strong><a href="https://github.com/amoshu121/credit-risk-lab">Credit Risk Lab</a></strong></p>
<p>Compare eight classifiers and inspect drift across eight months of fictional credit data.</p>
<sub>scikit-learn · XGBoost</sub><br>
<a href="https://amoshu121.github.io/credit-risk-lab/">Compare models</a> · <a href="https://github.com/amoshu121/credit-risk-lab/blob/main/src/credit_risk_engine/model.py">Benchmark</a>
</td>
<td width="50%" valign="top">
<a href="https://amoshu121.github.io/default-distance/"><img src="assets/default-distance.png" width="100%" alt="Grid of model solutions at varying volatility and equity"></a>
<p><strong><a href="https://github.com/amoshu121/default-distance">Default Distance</a></strong></p>
<p>Recover asset value by bisection and explore how volatility changes distance to default.</p>
<sub>Python · Numerical methods</sub><br>
<a href="https://amoshu121.github.io/default-distance/">Vary the rate</a> · <a href="https://github.com/amoshu121/default-distance/blob/main/dtd_service/model.py">Solver</a>
</td>
</tr>
</table>

### How I test my work

- **Model behavior** · [Check color interpolation and gradients](https://github.com/amoshu121/lut-studio/blob/main/test_lut.py) and [test tool calls with scripted responses](https://github.com/amoshu121/course-tools/blob/main/backend/tests/test_ai_generator.py).
- **Data quality** · [Test distribution shifts and monthly snapshots](https://github.com/amoshu121/credit-risk-lab/blob/main/test_pipeline.py) and [check that changing currency units preserves the result](https://github.com/amoshu121/default-distance/blob/main/test_model.py).
- **Application privacy** · [Keep service credentials out of saved backtests](https://github.com/amoshu121/quant-replay/blob/main/core/snapshots.py).
