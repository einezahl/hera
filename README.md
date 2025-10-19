# Hera - Neovim Plugin for Jupyter Notebooks
Something something about the importance of Jupyter notebooks and that most solutions offer accesss to iPython but not a full Jupyter integration.

## Dependencies
- `pynvim` offers control over neovim through python.
- `ipython-kernel`

## Connecting to NeoVim from pyenv
First we need to establish a connection between the running NeoVim server and a running ipython kernel. For now everything is done by hand and the NeoVim servername can be accessed from inside NeoVim by running `:echo v:servername` or to directly copy it to the clipboard on MacOS `:let @+ = v:servername`. Then we can access it from python `nvim = pynvim.attach('socket', path='SERVERNAME')` and execute commands, read and modify the buffer...

## Structure
The project can be divided into to different parts. First we have the ipython server running in the background receiving commands from the editor and returning the results. Second the `*.ipynb` files have to be displayed in a certain way. Each block should display the code in it and have additional information, like the cell execution count, time that it took to be executed, etc.

## Step-by-Step
### Execute NeoVim Code in ipython Terminal
First we need to receive code from NeoVim and execute it. I think a good first step would be to have a running neovim instance with some simple code. Then access that code from a second terminal that is running ipython and execute that code.
### Solution
Connect to the NeoVim server by attaching to its socket. Then get the code from buffer and run `exec` on it.
```python
import pynvim
nvim = pynvim.attach('socket', path='SERVERNAME')
buffer = nvim.current.buffer
command = "\n".join(buffer[:])
exec(command)
```

### Return the Output of that Code to NeoVim
Later we want to display the output that the ipython kernel returns directly in the NeoVim editor.
