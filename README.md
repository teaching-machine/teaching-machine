# Teaching-Machine
A machine that teaches other machines or humans.

In order to launch it from the command line or as a Python subprocess:
```bash
echo "Theodotos-Alexandreus: Can you teach it how to do it, machine?" \
  | uvx teaching-machine \
    --provider-api-key sk-proj-... \
    --github-token ghp_... 
```

Or, with a local pip installation:
```bash
pip install teaching-machine
```
Set the environment variables:
```bash
export PROVIDER_API_KEY="sk-proj-..."
export GITHUB_TOKEN="ghp_..."
```
Then:
```bash
teaching-machine -a multilogue.txt
```
Or:
```bash
teaching-machine multilogue.txt > response.txt
```
Or:
```bash
teaching-machine -a multilogue.txt > tmp && echo tmp > multilogue.txt
```

Or use it in your Python code:
```Python
# Python
import teaching_machine
```
