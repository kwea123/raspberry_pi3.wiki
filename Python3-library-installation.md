## Jupyter notebook
```
pip install jupyter
python3 -m pip install ipykernel
python3 -m ipykernel install --user
```
When running, run `~/.local/bin/jupyter notebook`, or add to `$PATH`
## Matplotlib
```
sudo apt-get install python3-matplotlib
# pip install hangs when running "Running setup.py install for numpy..." 
```
## Pyaudio
```
sudo apt-get install python3-pyaudio
```
## SpeechRecognition
```
pip3 install --no-cache-dir SpeechRecognition
```
**--no-cache-dir** is required to avoid `MemoryError`