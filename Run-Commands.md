Opens a text window which acts as a pseudo-terminal. Gives command-line access to active bfit objects. 

Press `ctrl+enter` to run all commands at, or below cursor position. 

The bfit toplevel instance is given as the variable `bfit`. Note that matplotlib plots are globally available and commands such as `plt.title("")` will apply themselves to the last selected plot, as is normal. Also, defined variables are not persistent between executions.  

Code application done through the `exec` command. 