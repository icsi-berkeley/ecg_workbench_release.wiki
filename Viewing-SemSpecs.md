contact: <seantrott@icsi.berkeley.edu>

***

The ECG Analyzer takes an input utterance and outputs a structured semantic analysis called a Semantic Specification (SemSpec). The ECG Workbench allows the user to enter a sentence or sentence fragment, parse the sentence, and view a graphical display of a SemSpec; the user can highlight boxes representing co-indexed semantic and constructional elements and view the tree structure of the sentence.

## Opening the Analyzer View

By default, the Analyzer window should already be open at the top of the ECG Workbench display. The view looks like this:

![(Analyzer view)](https://github.com/icsi-berkeley/ecg_workbench_release/blob/master/docs/analyzer_view.png).

If it's not open, you can open the View by going to _Window --> Open View --> Analyzer_.

![(Display for opening view)](https://github.com/icsi-berkeley/ecg_workbench_release/blob/master/docs/open_view.png)

## Parsing a sentence

To parse a sentence, simply enter text in the text box (above, the sentence "John saw the box" is entered). Alternatively, you can select a sentence from the set of "example sentences", which are those found in the [preferences file](https://github.com/icsi-berkeley/ecg_grammars/wiki/Preferences-File#example-sentences).

![(Example sentences)](https://github.com/icsi-berkeley/ecg_workbench_release/blob/master/docs/examples.png)

Then, press the white arrow in the green circle (the "playback" arrow). This instructs the ECG Analyzer to produce a SemSpec of the sentence.


## Viewing the final SemSpec

The ECG Workbench will automatically produce a visualization of the SemSpec. By default, this will take you to a text-based description of the SemSpec:

![(Text SemSpec for "John saw the box")](https://github.com/icsi-berkeley/ecg_workbench_release/blob/master/docs/semspec_original.png)

However, you can open up the graphical visualization by clicking on the other tabs at the bottom. Each tab displays a different interpretation or "parse" of the utterance. An excerpt of the graphical visualization is below:

![(Sample SemSpec for "John saw the box")](https://github.com/icsi-berkeley/framework_code/blob/master/docs/semspec_see.png)

The red highlighted boxes demonstrate co-indexed elements. To see all the co-indexed elements of a slot, click the box next to it, and they will appear in red.