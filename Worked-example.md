# Illustrative example
In the following we run G_String through an actual study, courtesy of Bao Quoc Le, MD, MSc from The Center for Advanced Training in Clinical Simulation (ATCS), University of Medicine and Pharmacy at Ho Chi Minh City, Vietnam.

A class of 99 medical students was divided into 12 groups. Six groups each were tested over two days. On each day 2 instructors rated the students of three groups each. Each student had to complete 40 items, each rated on a pass/fail scale.

# User Interface: Analysis
The basic user interface of G_String stays constant during use.

Use the menu bar at the top of the G_String application window to select the desired operation.

All information relevant to the actual operations are shown in the central panel. Throughout G analysis or data synthesis the user is guided step by step. Context-specific help is available via the Help option on the menu bar.

The bottom bar enables users to step through the operation. 

Besides providing access to context specific help, the Help menu also leads to background information, the manual for urGenova, as well as some administrative data relating to G_String and urGENOVA.
> ![Bao worked example screenshot 1](img/Bao_1.PNG)

There are two ways to start a G Analysis. Usually one chooses the ‘Start new’ from the ‘Action’ menu option. In this case all data and control language has to be entered by the user. The control language is entered in response to queries from G_String. Data are typically entered from a spreadsheet. If, however, users have a project in progress, they can select ‘Use Existing’. Thus users can select an existing control file, and step through already completed forms, changing and adding information as required.
> ![Bao worked example screenshot 2](img/Bao_2.PNG)

**Step 1**, one enters a suitable title for the project as an aid in identifying the data later. For illustration purposes we are using actual data provided by Dr. Bao Quoc Le with his kind permission.
> ![Bao worked example screenshot 4](img/Bao_4.PNG)

**Step 2** allows the addition of descriptive text, which contributes context information to assist the interpretation of results.
Note: None of the lines in this descriptive text field may begin with one of the reserved text field may begin with one of the reserved
keywords: *GSTUDY*, *COMMENT*, *OPTIONS*, *EFFECT*, *FORMAT*, *ANCHORS*, or *VARIANCES*.
> ![Bao worked example screenshot 5](img/Bao_5.PNG)

In **step 3** the designation for the facet of differentiation - ‘student’ - has to be entered, together with a unique, identifying lower case label – ‘s’. A toggle identifies whether the subject appears crossed or nested in the particular design. And finally, the number spinner allows the
user to select how many facets of generalization are involved.
> ![Bao worked example screenshot 6](img/Bao_6.PNG)

In **step 4**, the facets of generalization are entered, including their designation, a label, and whether they are crossed or nested.
> ![Bao worked example screenshot 7](img/Bao_7.PNG)

In *step 5* the facets have to be arranged in the same order as they appear in the data file. In this case, since ‘Student’ is nested in ‘Group’, the letter ‘s’ must be grabbed and moved down to ‘g’. The asterisk indicating ‘change of line’ stays with ‘s’; otherwise one needs to click on the label where the line changes.
> ![Bao worked example screenshot 8](img/Bao_8.PNG)

Now that the order of facets is correct, corresponding to the order of the data file, and each student’s scores appear on a separate line.
> ![Bao worked example screenshot 9](img/Bao_9.PNG)

**Step 6** establishes correct nesting by grabbing the corresponding label on the left, and dragging it over to the right, dropping it on the facet it is nested in. This process has to be repeated until the desired nesting order has been set. Once, no more orphan nested facets are left on the left, one can proceed to the next step.
> ![Bao worked example screenshot 10](img/Bao_10.PNG)

**Step 7** opens the actual data file. The correct formatting of the data file is described in section **‘Data File Format’**.
> ![Bao worked example screenshot 11](img/Bao_11.PNG)

In this case the first four fields on each line indicate the order index for each facet. They are not used explicitly for the urGenova calculations, therefore we set the spinner to skip the first four fields. Field width can be left at ‘8’.
> ![Bao worked example screenshot 16](img/Bao_16.PNG)

In **step 8** one specifies sample size for all five facets, one after the other. In this example, the study extends over two days (‘d’):
> ![Bao worked example screenshot 17](img/Bao_17.PNG)

For each of the two days there are two raters (‘r’):
> ![Bao worked example screenshot 18](img/Bao_18.PNG)

Each rater sees three groups of students (‘g’) on his day:
> ![Bao worked example screenshot 19](img/Bao_19.PNG)

But not every group contains the same number of students. If we add them all up, there are 99 students (‘s’):
> ![Bao worked example screenshot 20](img/Bao_20.PNG)

Every student, finally, has to complete all 40 items (‘i’) in the assigned time. ‘Items’ is crossed with the rest:
> ![Bao worked example screenshot 21](img/Bao_21.PNG)

Now we have the option of saving the completed Analysis Control file, to be reused or modified at a later stage. This can save a lot of time in the future. Just give it a suitable file name, and place it in the directory of choice.
> ![Bao worked example screenshot 22](img/Bao_22.PNG)

In **step 9**, we are ready to interpret the results. The screen confirms that urGenova could successfully process the data entered. The
scrollable window shows the standard urGenova output. It repeats the control input data and shows calculated mean values.

As we scroll down further the output shows a table of the calculated variance components. From here on G_String_L takes over again to calculate the
generalizability coefficients.
> ![Bao worked example screenshot 23](img/Bao_23.PNG)

Finally **step 10**: urGenova arrives at the variance components by statistical estimations. Some of the components can come out negative, which is formally nonsensical for squared quantities. The convention is to set these components to zero for further calculations. The ‘Consistency’ measure indicates the relative sum of all positive components. If ‘Consistency’ falls significantly below 1.0, results should be taken with caution.

The calculations of the generalizability coefficients are detailed in the output. Test results can be considered reliable, if E ρ2 reaches at least 0.8. For high impact exams, a threshold value of 0.9 is desirable.
> ![Bao worked example screenshot 24](img/Bao_24.PNG)

To the right of the scrolling window is a calculator for D-Studies. Let’s see what happens, if we double the number of items to 60: the generalizability coefficient rises from 0.64 to 0.73.

Finally it is wise to save the results of the analysis in a text file (File → Save Results).
> ![Bao worked example screenshot 26](img/Bao_26.PNG)


# User Interface: Synthetic Data Sets
G_String_L features the ability to construct synthetic data sets based on individual research designs with realistic variance components, using a similar graphical user interface as that provided for the Analysis as described above.

Such synthetic data sets can be fed directly to Analysis. They provide at least two benefits:
1. Instructors can painlessly construct data sets for students to practice G-analysis skills.
1. Researchers can try out various research architectures, based on identical subject variances and experimental designs in order to optimize reliability of their potential findings.

Choose Action → ‘Synthesize Data’ in the top menu bar to start the process. In analogy to Analysis, Synthesis can also be invoked based on a previously constructed script by selecting ‘Synthesize Again’.
> ![Bao worked example screenshot 28](img/Bao_28.png)

As in Analysis, the user starts by entering a short verbal description on purpose, context, and design. This can often help later in clarifying some
issues.
> ![Bao worked example screenshot 29](img/Bao_29.png)

The next four steps are identical to the ones in Analysis, and therefore will not be described here.

Since the purpose of ‘Synthesis’ is to generate a data set file, the next step requires us to specify sample sizes for all facets identically to the Analysis. We will skip here the steps after ‘Day’ in our chosen example.
> ![Bao worked example screenshot 30](img/Bao_30.png)

After we have finished specifying all the sample sizes, we have to specify the desired score range in integers from the minimum (floor) to maximum value (ceiling), and the expected mean value as decimal value in between. In this example we simply expand the score scale from the Analysis by a factor 10.
> ![Bao worked example screenshot 31](img/Bao_31.png)

This is probably the most complex entry form. From the design data you have entered, G_String_L has determined all possible facet combinations and interactions. In this example, there are nine variance components to be specified. Since variances are quadratic forms, we have to multiply the
original variance components from the results of Analysis by a factor 100.
> ![Bao worked example screenshot 32](img/Bao_32.png)

You now have the option of saving the Synthesis control file for reuse in various ‘what if” experiments. You will also have to save the newly generated, synthetic data set. Don’t forget to save the synthetic data!
> ![Bao worked example screenshot 32](img/Bao_32.png)

Next G_String_L informs you how the Synthesis went. Remember that this is a Monte-Carlo type operation. The Normal Distribution goes from -∞ to +∞, so some results will be outside the allowed range and have to be constrained. As a consequence the resulting variance components will be somewhat smaller than the input values.
> ![Bao worked example screenshot 33](img/Bao_33.png)