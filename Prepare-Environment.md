### Guide to setup this project locally

Note: Instruction documented based on MacOS, for Windows users changes may apply.

1. Create a directory, `Sandbox` at home path
```bash
cd ~
mkdir Sandbox
cd Sandbox
```
2. Clone the git repo
```bash
git clone https://github.com/BigDataIA-Summer2022-Team04/Assignment_01.git
cd Assignment_01
```

3. Create a python virtual environment on the working directory, using python 3.9.x version
```bash
python3.9 -m venv spyplane
```

4. Activate the virtual environment 
```bash
source spyplane/bin/activate
```

5. Before installing packages, add `pyarrow` to `requirements.txt`
```bash
pip install -r requirements.txt
```

6. Request key file to connect to BigQuery [link](https://forms.office.com/r/Hg6LfjhrXc) <br> `key.json` file to be send over email

7. Copy the absolute path of the key.json file and add it to `API/.env` file
```
BQ_KEY_JSON = '/past/your/absolute/path/key.json'
```

8. Execute the function using, default input configured in the script
```bash
python API/type_aircraft.py
```
9. For reference to user guide refer [link](https://northeastern-my.sharepoint.com/:w:/g/personal/anand_pi_northeastern_edu/EVCGEGn7zgBGgwLJU3g2alkBaIpql3JEt5ppk1MDg1f5yw?e=FJIRsV) (access with northeastern account)