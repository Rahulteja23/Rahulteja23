# Rahul Teja Kotta

I’m a B.Tech student in Computer Science and Engineering (AI) at Amrita Vishwa Vidyapeetham, Amaravati. I’m looking for **AI/ML engineering internships in India**.

I build Python applications and test how models behave on unfamiliar data. The project links below open the versions currently under review.

## [Headline Lab](https://github.com/Rahulteja23/Fake-News-Detection/tree/ac7901277c83f9bfdd574e637df8736a12435e12)

**[Download the offline demo](https://github.com/Rahulteja23/Fake-News-Detection/raw/ac7901277c83f9bfdd574e637df8736a12435e12/results/HeadlineLab.zip)** · Unzip it and open `HeadlineLab.html` in a browser. Change a headline to see which words drive the prediction. The model predicts dataset labels and cannot verify facts.

On 21,266 headlines, each test fold held out entire source domains. TF-IDF with logistic regression scored **0.750 macro-F1** against **0.682** for a PyTorch CNN. The CNN caught 104 more FAKE-labelled headlines but falsely flagged 1,725 more REAL-labelled ones. That trade-off is why the demo uses the linear model.

[Benchmark](https://github.com/Rahulteja23/Fake-News-Detection/blob/ac7901277c83f9bfdd574e637df8736a12435e12/results/benchmark.json) · [PyTorch model](https://github.com/Rahulteja23/Fake-News-Detection/blob/ac7901277c83f9bfdd574e637df8736a12435e12/src/cnn.py) · [FastAPI service](https://github.com/Rahulteja23/Fake-News-Detection/blob/ac7901277c83f9bfdd574e637df8736a12435e12/src/api.py) · [Automated checks](https://github.com/Rahulteja23/Fake-News-Detection/actions/runs/52892565203)

<details>
<summary>Preview the headline explorer</summary>

![A sample headline with five words ranked by their contribution to the prediction](https://raw.githubusercontent.com/Rahulteja23/Fake-News-Detection/ac7901277c83f9bfdd574e637df8736a12435e12/results/demo.png)

</details>

## [Hospital delivery robot](https://github.com/Rahulteja23/AI-Robot-Sensor-Webots/tree/ea6c89e6ada54e377c928d6cd1cc0cffa4793eb0)

The first simulation split had no STOP examples. Holding out four complete missions gave 4,082 test actions, including 90 stops. A Random Forest matched **37 of 90** stops and produced 10 false stops. An SVM matched **47 of 90** and produced 133 false stops.

[Watch the simulation](https://github.com/Rahulteja23/AI-Robot-Sensor-Webots/blob/ea6c89e6ada54e377c928d6cd1cc0cffa4793eb0/results/sample_offline_run/mission_animation.gif) · [Mission results](https://github.com/Rahulteja23/AI-Robot-Sensor-Webots/blob/ea6c89e6ada54e377c928d6cd1cc0cffa4793eb0/results/mission_holdout.json) · [Navigation tests](https://github.com/Rahulteja23/AI-Robot-Sensor-Webots/actions/runs/52891550765)

## [CampusFlow AI](https://github.com/Rahulteja23/Campusflow-AI/tree/e2aadd6fc1f2a5a7453d0229d43b2f8b542b8812)

I led a four-person team building a student service portal with FastAPI, React and SQLite. The backend checks model replies, falls back to local rules when needed and routes requests to a matching department. Integration tests follow a fee refund from submission to officer assignment using synthetic data.

[Classifier](https://github.com/Rahulteja23/Campusflow-AI/blob/e2aadd6fc1f2a5a7453d0229d43b2f8b542b8812/backend/app/services/ai/classifier.py) · [Workflow tests](https://github.com/Rahulteja23/Campusflow-AI/blob/e2aadd6fc1f2a5a7453d0229d43b2f8b542b8812/backend/tests/test_routing_workflow.py) · [Automated checks](https://github.com/Rahulteja23/Campusflow-AI/actions/runs/52892194863)
