#Analysis Generator

Given a corpus and a feature set, one can now perform complexity analyses. Each analysis extracts a set of features from the designated
corpus. Results of the analysis are then persisted into the system database and may be downloaded to the user's local machine for further processing.

**To create a new analysis**, the button *New Analysis* needs to be clicked. Then the analysis' name and its description can be entered and the user can select a corpus and a feature set.

**To run the analysis**, the user can click the run button. Multiple analysis can run at the same time and the user can interrupt a running analysis using the pause button.

**To export the results of the analysis**, one can click the button in the *Result* column of the table. This will download a csv file containing the results. Every line contains a feature value and the corresponding meta information: *Text_id* (the text on which the feature was calculated on), *Tags*, *Text_Title*, *Feature_id* and the *Feature_Name*.

**To visualize the results**, the user can now use the [Result Visualizer](ResultVisualizer) module.