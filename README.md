# Media recomender
Type in the name of a movie or show and get a recomendation on what you should watch next
## How it works
This program uses an api from TMDB for both it's movie and show recomendation.

By default will it always look for movies if not toggeled to TV shows.
### prerequisites
You will need a TMDB api key which are free to get. You will also need to have these installed before continuing:

Python version 3.14 or newer

tmdbv3api python library 
```python
pip install tmdbv3api
```
python-dotenv 
```python
pip install python-dotenv
```
PyQt6 
```python
pip install PyQt6
```
### script
1. Paste in your API key inside the KEYS-example.env file and rename it to KEYS

2. run Main.py and enjoy the program 
### Pyinstaller
1. Paste in your API key inside the KEYS-example.env file and rename it to KEYS
2. If you dont have pyinstaller already installed, you can run this command
```powershell
pip pyinstaller
``` 
3. Running this command builds the project into a single .exe file using settings already given in a spec file 
```powershell
pyinstaller --clean –noconfirm Main.spec
```
4. a new folder called dist and build should have appeared now. the .exe file is inside the dist folder