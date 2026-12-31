# Rahul Teja Kotta

I’m a B.Tech student in Computer Science and Engineering (AI) at Amrita Vishwa Vidyapeetham, Amaravati. I’m looking for **AI/ML engineering internships in India**.

I build Python applications and test how they behave when the data changes. Two questions guide my work. Does the model beat a simple baseline? When should it decline to answer?

**[Try Headline Lab](https://headline-lab-rahulteja23.vercel.app/)** · [See Memora in action](https://github.com/Rahulteja23/Memora#memora) · [Watch the robot simulation](https://github.com/Rahulteja23/AI-Robot-Sensor-Webots/blob/main/results/sample_offline_run/mission_animation.gif)

## [Headline Lab](https://github.com/Rahulteja23/Fake-News-Detection)

I compared four classifiers on **21,266 headlines** using five folds that held out entire source domains. Logistic regression with TF-IDF scored **0.750 macro-F1**, ahead of a PyTorch CNN at **0.682**. The CNN caught 104 more FAKE-labelled titles but falsely flagged 1,725 more REAL-labelled ones. That trade-off led me to use the linear model in the live demo.

Change a headline to see which words drive its score. The model predicts dataset labels and cannot verify facts. Daily checks exercise the public API. Changes to training code or data trigger retraining and MLflow records the candidate for review.

[Benchmark](https://github.com/Rahulteja23/Fake-News-Detection/blob/main/results/benchmark.json) · [Model versioning](https://github.com/Rahulteja23/Fake-News-Detection/blob/main/ops/README.md) · [Service checks](https://github.com/Rahulteja23/Fake-News-Detection/actions/workflows/monitor.yml) · [Offline demo](https://github.com/Rahulteja23/Fake-News-Detection/raw/main/results/HeadlineLab.zip)

## [Memora](https://github.com/Rahulteja23/Memora)

What happens when a teammate proposes a new deadline and nobody agrees? Memora uses MiniLM vector search, a timeline of confirmed changes and local FLAN-T5 generation. Each answer cites the message that supports it.

On 28 held-out questions about **synthetic messages**, Memora returned the correct fact and source for **19 of 20** answerable questions and declined **6 of 8** unsupported ones. One mistake was citing the video deadline when asked about a report that had yet to be announced.

[Retrieval code](https://github.com/Rahulteja23/Memora/blob/main/memory.py) · [All 28 results](https://github.com/Rahulteja23/Memora/blob/main/results/holdout-rag.json) · [Tests](https://github.com/Rahulteja23/Memora/tree/main/tests)

## [Hospital delivery robot](https://github.com/Rahulteja23/AI-Robot-Sensor-Webots)

The first simulation split had no STOP examples. Holding out four complete missions gave 4,082 test actions, including 90 stops. A random forest detected **37 of 90** with 10 false stops. An SVM detected **47 of 90** with 133 false stops. Both missed too many stops for use outside simulation.

[Mission results](https://github.com/Rahulteja23/AI-Robot-Sensor-Webots/blob/main/results/mission_holdout.json) · [Evaluation code](https://github.com/Rahulteja23/AI-Robot-Sensor-Webots/blob/main/experiments/mission_holdout.py)

## [CampusFlow AI](https://github.com/Rahulteja23/Campusflow-AI)

I led a four-person team building a student service portal with FastAPI, React and SQLite. The backend validates model replies and falls back to local rules when needed. The integration tests follow a synthetic fee refund request from submission to officer assignment.

[Classifier](https://github.com/Rahulteja23/Campusflow-AI/blob/main/backend/app/services/ai/classifier.py) · [Routing tests](https://github.com/Rahulteja23/Campusflow-AI/blob/main/backend/tests/test_routing_workflow.py)

## Open source

I submitted [Rank-BM25 pull request #77](https://github.com/dorianbrown/rank_bm25/pull/77) to support documents supplied as one-shot token iterators. The regression tests compare index statistics and ranking scores across three BM25 variants. The pull request documents the AI assistance used for the patch and tests.
