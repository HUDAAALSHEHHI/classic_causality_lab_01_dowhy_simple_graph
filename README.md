🧠 Comprehensive Explanation

This experiment demonstrates how causal inference differs from simple statistical correlation by using the DoWhy library to estimate the true causal effect of one variable on another.
We created a synthetic dataset simulating the relationship between students’ motivation, their study hours, and their final grades. While both motivation and study time correlate with performance, only the latter has a direct causal influence when controlling for confounding variables.
The goal is to visualize and quantify this relationship using a causal graph, allowing the researcher to interpret and validate causal assumptions instead of relying solely on correlations.

✏️ Objective

To build and analyze a Directed Acyclic Graph (DAG) representing causal relationships, estimate the causal effect of study hours on grades, and confirm that the detected influence aligns with the underlying data-generating mechanism. This helps establish a methodological bridge between causal reasoning and machine learning modeling.

📘 Results

The estimated causal effect was approximately 0.798, which closely matches the true causal coefficient (0.8) embedded in the data. This demonstrates that DoWhy successfully identified the causal relationship between study_hours and grade while properly adjusting for motivation as a confounder.
The experiment confirms that causal analysis enhances interpretability, offering researchers a more robust foundation for decision-making and hypothesis validation.

📗 Notes

The experiment relies on linear regression as the causal estimator; more complex estimators (e.g., doubly robust or propensity-score-based) can be used for real-world data.

Visualization of the causal graph assists in understanding dependencies and guides variable selection.

Researchers can extend the analysis to test intervention scenarios using DoWhy’s do() operator to simulate changes in treatment variables.

The consistency between the true and estimated effects validates the reliability of causal inference tools in controlled experimental contexts.
