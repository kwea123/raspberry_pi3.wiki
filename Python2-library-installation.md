## Jupyter notebook
```
pip install jupyter
python2 -m pip install ipykernel
python2 -m ipykernel install --user
```
When running, run `~/.local/bin/jupyter notebook`, or add to `$PATH`
## Matplotlib
```
sudo apt-get install python-matplotlib
# pip install hangs when running "Running setup.py install for numpy..." 
```
## Pyaudio
```
sudo apt-get install python-pyaudio
```
## SpeechRecognition
```
pip install --no-cache-dir SpeechRecognition
```
**--no-cache-dir** is required to avoid `MemoryError`