When making changes to a grammar, developing a new grammar, or combining grammars, it is useful to have a method for testing that certain sentences still parse successfully. A new addition to the ECG Workbench is the Sentence Test Runner View, which allows a grammar developer to test a suite of sentences automatically; the view then indicates how many of the sentences passed, how many failed, and how long it took to initialize the Analyzer and parse the sentences. This sort of batch testing is useful as an evaluation metric of one's grammar.

***

## Opening the View

To open the view, navigate to _Window –> Open View –> Other_, which will pull up a menu.

![menu](https://github.com/icsi-berkeley/ecg_workbench_release/blob/master/docs/test_runner1.png)

Once the menu is opened, open the _ECG_ folder, and highlight/double-click the _Sentence Test Runner View_.

![Selecting view](https://github.com/icsi-berkeley/ecg_workbench_release/blob/master/docs/test_runner2.png)

This will open up the testing view, which should look like the image below, though maybe with different sentences. The sentences themselves are generated automatically from the EXAMPLE_SENTENCES field in the preferences file.

![View](https://github.com/icsi-berkeley/ecg_workbench_release/blob/master/docs/test_runner_final.png)

## Running Sentences

Running sentences is as simple as checking the box next to the sentences you want to test (or clicking "Select All"), then pressing the green playback button.
