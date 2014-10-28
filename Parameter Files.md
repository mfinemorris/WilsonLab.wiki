<h1>Parameter Files</h1>

<b>What are Parameter Files?</b>
Parameter Files are plain text files in which you can define parameters for the single cell somatic and dendritic burster notebooks. They are semipermanent records of past sessions 

<b>Why create Parameter Files?</b>
Parameter Files are useful if you want to define your own set of default parameters for the single cell bursting models.

<b>Creating parameter load files for use in the somatic and dendritic burster notebooks</b>
1. Make a text file in the same directory as the notebook with which you will use it. Give it a name that is indicative of its purpose or that will help you differentiate it from other such files. You may want to specify if it is meant to be used with the somatic burst notebook or the dendritic burst notebook, as they use slightly different models with different variable names and will probably not be cross-compatible.
2. 

To create a file in which to specify your own parameters
Note
note that pound signs ('#') indicate the start of a comment and everything in a line which appears after a pound sign will be ignored.
(Please do not change the file called default.txt! If you want to create a load file with mostly default values, please copy the file and change the parameters in this new file.), 