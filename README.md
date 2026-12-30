# neuron-subtype-distance-analyzer

Here's how you can run the SVG Analysis Code with Docker! 
Docker allows you to run the project without installing Python dependencies independently. This guide was made on the original repo, however this is an updated version which reflects the file paths found on this new version of the repo. This version also is more specific and provides some more clarity and what results should look like for those who run it themselves.
Also, please note that I'm using PowerShell commands for this example as I work on PC almost exclusively. Apologies if you're on Linux or MacOS, please be aware that you will likely have to change some of these commands when writing in the terminal :,)

Step 1: Install Docker
Here is the official download link: https://docs.docker.com/get-started/get-docker/
This works way better on PC using the Desktop version, but on MacOS it also works fine :-) 
* Please note: It may ask you to install a Linux Subsystem for Windows and Ubuntu; PLEASE DO THIS via the terminal commands. The installer should guide you through the whole process on what to write in your terminal/PowerShell. Once you've done this and have signed in, your Docker menu should pop up!

You can verify the installation by typing the terminal ```command docker --version```

FILES NEEDED FOR DOCKER PROJECT ROOT (in this case, snc_svg_analysis): 
- Dockerfile (NOT Dockerfile.txt!!! You can make it as a .txt file first, but then you have to remove .txt later on. You can do this directly from the terminal by writing ```Rename-Item -Path "Dockerfile.txt" -NewName "Dockerfile"``` if you're using PowerShell.)
- requirements.txt

This is the code which needs to be included in each file inside the project root: 
Dockerfile: 
```
FROM python:3.11-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    MPLBACKEND=Agg

WORKDIR /app

COPY requirements.txt /app/requirements.txt
RUN pip install --no-cache-dir --upgrade pip \
    && pip install --no-cache-dir -r /app/requirements.txt

COPY . /app

CMD ["python", "main.py", "--help"]
```

requirements.txt: 
```
numpy
pandas
Pillow
PyYAML
matplotlib
svgpathtools
svgwrite
statsmodels
```

Step 2: Navigating Layout of Commands
- Input files are in the inputs/ directory
- Output files are in the outputs/ directory
  - Every output should be a folder which includes the following files: 
  ![App screenshot]("C:\Users\miaaz\Pictures\Screenshots\Screenshot 2026-12-29 213808.png")
- The main entrypoint is main.py, and to run the batch, you'll use run_all.sh

Prior to running the script, you'll want to ensure that your directory is to the ENTIRE repo, not just one folder. If you have the directory in one specific folder when you run the command in the terminal, it will not be able to find the input or configuration files.
When running the script, it accepts two file types: 
- a .svg file: ```--svg <relative path to svg file>```
  - in the case of this repo, the path is ```inputs/immunoanalysis_inputs/"insert file name here".svg```

- a .zip file: ```--svg-zip <relative path to zip file>```
  - in the case of this repo, the path would be ```inputs/immunoanalysis_inputs/"insert file name here".zip```

The script requires a Case ID. In this sample script, the case ID is SAMPLE_001. But in an actual case, the case number would be placed in the Case ID section.
- This would be written out as: ```--case id SAMPLE_001```
The script can also contain a configuration file. In the case of this repo, the path for it would be written out as: ```--config snc_svg_analysis/configv3.1.yaml```

Your final command should look like: 
```
docker run --rm -v "${PWD}:/app" snc-svg-analysis python snc_svg_analysis/main.py --svg inputs/immunoanalysis_inputs/"insert file name here".svg --case-id SAMPLE_001 --config snc_svg_analysis/configv3.1.yaml
```

The batch script usage is: 
```
bash run_all.sh <input_dir> <config_file> <IMMUNO|RNA>
```




