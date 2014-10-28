<h1>Parameter Files</h1>

<h3>What are Parameter Files?</h3>
Parameter Files are plain text files in which you can define parameters for the single cell somatic and dendritic burster notebooks.

<h3>Why create Parameter Files?</h3>
Parameter Files are useful if you want to define your own set of default parameters for the single cell bursting models and retain these parameters for use during future sessions. While it is possible to enter parameters directly into the notebook (into the designated cell), it is mostly to be used for quick experimentation and should not be used as a permanent parameter storage.

<h3>Creating parameter load files for use in the somatic and dendritic burster notebooks</h3>
1. <b>Make a text file in the same directory as the notebook with which you will use it.</b> (Please do not change the file called default.txt! If you want to create a load file with mostly default values, please copy the file and change the parameters in this new file.) Give it a name that is indicative of its purpose or that will help you differentiate it from other such files. You may want to specify if it is meant to be used with the somatic burst notebook or the dendritic burst notebook, as they use slightly different models with different variable names and will probably not be cross-compatible. 
2. <b>Enter the parameters into the file</b>At some point there will be a cell that you can run to automatically print the parameter definitions into the file in the proper format, but for now this must be done manually by selecting and copying the text in the notebook cell in which the parameters are defined and pasting it directly into your text file. 

<b>Note: </b> Pound signs ('#') indicate the start of a comment. Everything in a line following a pound sign will be ignored.
