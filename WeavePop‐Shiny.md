### Using the Shiny App to extract information from the database

#### In a local machine

1) Move the database to `query_database/`
```
mv results/02.Dataset/database.db query_database/
```
2) Install the environment
```
mamba env create --file query_database/shiny.yaml
```
3) Activate the environment  
```
conda activate shiny
```
4) Run the Shiny App  
```
shiny run app.py
```
5) Use the app in a browser: Copy the link that appears in the output (e.g. http://127.0.0.1:8000) and paste it into your web browser. Don't close the terminal while you are using the app.  

#### In a remote machine:  
If you have WeavePop and your results in a remote machine you can either download `query_database/` and the `results/02.Dataset/database.db` file into `query_database/`, do the installation, and use the WeavePop-Shiny locally, 
or use VSCode with the Remote extension and Shiny extension to use the WeavePop-Shiny remotely.

<div style="text-align: center;">
  <img src="https://github.com/magwenelab/WeavePop/blob/main/.figs/shiny.png" alt="Shiny window example" />
</div>