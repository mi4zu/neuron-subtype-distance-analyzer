# neuron-subtype-distance-analyzer

Here's how you can run the SVG Analysis Code with Docker! (12/29/2026: NOT COMPLETE - STEP 5B TESTING IN PROGRESS)
Docker allows you to run the project without installing Python dependencies independently. This guide was made on the original repo, however this is an updated version which reflects the file paths found on this new version of the repo. This version also is more specific and provides some more clarity and what results should look like for those who run it themselves.

Also, please note that I'm using PowerShell commands for this example as I work on PC almost exclusively. Apologies if you're on Linux or MacOS, please be aware that you will likely have to change some of these commands when writing in the terminal :,)

## Step 1: Install Docker
Here is the official download link: https://docs.docker.com/get-started/get-docker/

This works way better on PC using the Desktop version, but on MacOS it also works fine :-) 

*** Please note: It may ask you to install a Linux Subsystem for Windows and Ubuntu; PLEASE DO THIS via the terminal commands. The installer should guide you through the whole process on what to write in your terminal/PowerShell. Once you've done this and have signed in, your Docker menu should pop up! ***

You can verify the installation by typing the terminal ```command docker --version```

### FILES NEEDED FOR DOCKER PROJECT ROOT (in this case, snc_svg_analysis): 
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

## Step 2: Navigating Layout of Commands
- Input files are in the inputs/ directory
- Output files are in the outputs/ directory
  - Every output should be a folder which includes the following files: 
 <img width="631" height="288" alt="Screenshot 2026-12-29 213808" src="https://github.com/user-attachments/assets/321a3aa9-4cb1-45fc-a9b4-0a10ed3ea272" />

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

## Step 3: Building An Image 
From the project root (snc_svg_analysis), this is the command you can use to build an image: 
``` 
docker build -t snc-svg-analysis .
```
(Please don't forget the period at the end.)
When you open the image in the Docker container, it should look like this: 

<img width="553" height="210" alt="Screenshot 2026-12-29 221907" src="https://github.com/user-attachments/assets/4edad811-48c7-40ed-a851-c14ea2945e8f" />

This created an image named snc-svg-analysis. 

## Step 4: Running the Interactive Container
This code uses an interactive Docker container. Essentially what this means is that the commands typed out on your computer's terminal are directly connected to the Docker's container shell. This allows you to run multiple things simultaneously and see the outputs in an isolated environment in real time. 

If you want to open a container shell, use this command: 
```
docker run --rm -it -v "${PWD}:/app" snc-svg-analysis bash
```
- ```-it``` allows you to open an interactive terminal
- ```--rm``` removes the container after it exits
- ```-v "${PWD}:/app"``` will put the current project folder into the container at /app.

When you run the container shell, it should then show you a new root with the format ```root@"insert randomized number here":/app#```: 

<img width="233" height="20" alt="Screenshot 2026-12-29 225428" src="https://github.com/user-attachments/assets/1a66981d-523d-4afb-bc34-5379472ae121" />

You can type and write code right after that app# statement. 

## Step 5a: Running A Single File 
Your final command should look like: 
```
docker run --rm -v "${PWD}:/app" snc-svg-analysis python snc_svg_analysis/main.py --svg inputs/immunoanalysis_inputs/"insert file name here".svg --case-id SAMPLE_001 --config snc_svg_analysis/configv3.1.yaml
```
*** This example of a final command uses a .svg file. If you would like to use a .zip file, please see the file type code block in Step 2. ***

Your output can be found in: 
```
outputs/data/processed_v3_1/immuno_analysis/
```

## Step 5b: Running a Batch (still working on testing this and updating it for the current repo)
### For Immunoanalysis .svg files (found in ```inputs/immunoanalysis_inputs```)
```
docker run --rm -v "${PWD}:/app" snc_svg_analysis bash snc_svg_analysis/bash/run_all.sh inputs/immunoanalysis_inputs snc_svg_analysis/configv3.1.yaml IMMUNO
```
### For RNA Analysis .svg files (found in ```inputs/rna_scope```)
```
docker run --rm -v "${PWD}:/app" snc_svg_analysis bash snc_svg_analysis/bash/run_all.sh inputs/rna_scope snc_svg_analysis/configv3.1.yaml RNA
```
The batch script usage is: 
```
bash run_all.sh <input_dir> <config_file> <IMMUNO|RNA>
```
This batch script does 3 things: 
- processes all matching .svg files in the input directory
- write per-case outputs to ```outputs/data/processed_v3_1/immuno_analysis/```
- writes a QC summary .csv file under the name ```qc_summary.csv```

#### Some Additional Docker Command Shortcuts

List local images: 
```
docker images
```

Run a command in the image: 
```
docker run --rm -v "$PWD:/app" snc-svg-analysis python snc_svg_analysis/main.py --help
```

Remove an image: 
```
docker rmi snc-svg-analysis
```

### Thank you for reading! These files and code are still in progress, and are actively being changed and debugged. This README will update accordingly!
### - Mia


