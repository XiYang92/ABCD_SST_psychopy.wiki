Welcome to the ABCD_SST_psychopy wiki!

This is an Oregon Sleep Lab's psychopy version of the Stop Signal Task from ABCD (https://abcdstudy.org/families/abcd-fmri-tasks-and-tools/) with updates (Garavan et al., 2021).

Note: 
- only one time version is available
- the script needs to be optimized to enhance timing accuracy as each trial is inconsistently (on average) 35ms longer than expected
- relatedly, probably due to timing accuracy, refresh rate, and non-optimal scripts, occasionally key presses (right between routines) may not be detected and result in omission trials 
- see comments in the code to see how fixation duration calculation may be different (from ABCD's) for certain trial types
- block-based performance feedback is added. Refer to script comments for detailed explanations