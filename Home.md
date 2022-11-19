# env-template
Clone the contents.
```
git clone https://github.com/5dwdvd/env-template .
```
Edit the conda environment.yml with dependencies. Rename the package.
```
package/
├─ __main__.py
├─ plot.py
```
Create the conda environment and activate.
```
conda env create -f environment.yml
conda activate [NAME]
```
Use poetry in the conda environment.
```
poetry init --python=~3.9
```

Then `poetry add`. Python 3.9 prevents scipy error in Mac M1.