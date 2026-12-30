# Rahul Teja Kotta

I study Computer Science and Engineering (AI) at Amrita Vishwa Vidyapeetham, Amaravati. I build Python applications around machine learning, from simulated robot navigation to student request routing. I’m looking for AI/ML engineering internships in India.

## Selected work

### [Hospital delivery robot](https://github.com/Rahulteja23/AI-Robot-Sensor-Webots)

How often does a learned model agree with a navigation controller? In a three-floor hospital simulation, I compared a Random Forest and an SVM against the navigator’s actions. On 1,190 held-out steps, their macro-F1 scores were **0.746** and **0.555**. That split contained no STOP examples, so it couldn’t measure stop recall.

[Watch the offline simulation](https://github.com/Rahulteja23/AI-Robot-Sensor-Webots/blob/main/results/sample_offline_run/mission_animation.gif) · [Inspect the evaluation](https://github.com/Rahulteja23/AI-Robot-Sensor-Webots/blob/main/experiments/model_comparison.py) · [Check the results](https://github.com/Rahulteja23/AI-Robot-Sensor-Webots/blob/main/results/sample_offline_run/model_comparison.json)

### [CampusFlow AI](https://github.com/Rahulteja23/Campusflow-AI)

I led a four-person team building a student service portal with FastAPI, React and SQLite. Students submit requests in plain language. The backend assigns a department and priority, with local keyword rules available when the model API is unavailable.

[Request classifier](https://github.com/Rahulteja23/Campusflow-AI/blob/main/backend/app/services/ai/classifier.py) · [Workflow service](https://github.com/Rahulteja23/Campusflow-AI/tree/main/backend/app/services/workflow)

### [Headline classification](https://github.com/Rahulteja23/Fake-News-Detection)

I used TF-IDF and Naive Bayes to predict dataset labels from news headlines. The key question is how many headlines in the minority class the model misses, even when overall accuracy looks high.

[Training and evaluation code](https://github.com/Rahulteja23/Fake-News-Detection/blob/main/src/model.py)
