The Token Tool is a GUI that allows a user to easily add vocabulary to an ECG grammar, as well as linking the vocabularies between the [language and action sides](https://github.com/icsi-berkeley/ecg_framework_code/wiki) of a given application.

![Token Tool](https://github.com/icsi-berkeley/ecg_workbench_release/blob/master/docs/token_tool.png)


***
# Opening the Tool

To use the Token Tool, you first need to open the view. This is done by navigating to _Window –> Open View –> Other_, and then selecting the _Token Adder_ view under the _Token_ folder (see figure below).

![Open View 1](https://github.com/icsi-berkeley/ecg_workbench_release/blob/master/docs/docs-view1.png)

![Open View 2](https://github.com/icsi-berkeley/ecg_workbench_release/blob/master/docs/docs-view2.png)

# Defining a Token

Let's say you want to add a new kind of action to your system, such as the word _dash_. First enter the token _lemma_ and select the "parent type":

![Selecting a Parent Type](https://github.com/icsi-berkeley/ecg_workbench_release/blob/master/docs/self_motiontype.png)

Then select the ontology file and token file you want to add this new token information to; by default, these will be set to the first value in the corresponding entry in the preferences file.

Then, you'll want to select the role to modify. In the image below, we've selected the `self.m.actionary` role, and set the value to `@dash`. 

![Selecting role to modify](https://github.com/icsi-berkeley/ecg_workbench_release/blob/master/docs/dash.png)

In this case, the application may not know what `@dash` means, so we can also set an _application mapping_, which produces a file as seen below. In the resulting n-tuple, `@dash` will be mapped onto `move`. 

![Robot mappings](https://github.com/icsi-berkeley/ecg_workbench_release/blob/master/docs/robotmaps.png)

We can also modify other roles, such as `self.m.speed`. Parameterizing the action like so will affect how the action-side (Problem Solver) carries out the action; in this case, we've defined _dash_ to mean: "Use the same motor routine as you would for _move_, but do this faster."

![Speed role](https://github.com/icsi-berkeley/ecg_workbench_release/blob/master/docs/speed.png)