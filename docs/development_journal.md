
# Breast Cancer Healthcare Analytics Development Journal

## Step 1: Getting the Dataset

Download the dataset by pressing the download button at this link:
https://www.cbioportal.org/study/clinicalData?id=brca_metabric 

![[1.png]]

## Step 2: Initial Data Exploration using Pandas

I explored the data using pandas and found the following information:

Out of 97851 cells, 10928 are missing. This amounts to 11.168% of the data.

Here is a breakdown of the missing values:
![[2.png]]

## Step 3: Creating the Pipeline

In Databricks, I created a new notebook for PySpark.

![[Pasted image 20261205113321.png]]

I also created a new Unity Catalog Volume to store the dataset.

After uploading the dataset to the volume, I read that data into a PySpark DataFrame:

![[Pasted image 20261205115303.png]]

### Step 3a: Bronze Layer

I cleaned up the column names and wrote the DataFrame into a Bronze Delta Table:

![[Pasted image 20261205120800.png]]

### Step 3b: Silver Layer 

Here I type casted the columns to their appropriate types and wrote the Dataframe into a Silver Delta Table:

![[Pasted image 20261205125647.png]]

Then I checked for null values and found that the number of missing values in PySpark were significantly less than what I had seen when I initially explored the data in pandas. 
I explored the columns further and found out that the dataset represents null values using the string "NA". Pandas had automatically detected that as a null value but PySpark didn't. So I went back and replaced the "NA" strings with actual null values.

I fixed this by adding this line in the above code. 

![[Pasted image 20261205133229.png]]

I checked the null values later and now they were the same as the ones I had seen in pandas. Voilà!
### Step 3c: Gold Layer

I selected the necessary columns from the silver delta table and also created a new age group column which allows us to segment ages better as compared to the floating point age value given in the dataset.

![[Pasted image 20261205143716.png]]

## Step 4: Connecting Databricks to Looker

I went to the SQL Warehouses tab, selected Serverless Starter Warehouse. Then I went into the connection details section and copied my Server Hostname and HTTP path into notepad. We will need these when we connect our database to Looker.

![[Pasted image 20261205152830.png]]
After this I went to my profile on the top right corner -> Settings -> Developer -> Access tokens -> Manage -> Generate New Token. I named it Looker Studio and gave it the BI Tools (Read and Restricted query permission). After that I copied the token. This will be useful later on in Looker Studio.

I entered those credentials in the Databricks connector inside looker studio and ran a query to fetch the Gold Delta Table from Databricks:
![[Pasted image 20261205174731.png]]

## Step 5: Data Analysis and Visualization
I started off by adding some KPI Scorecards to my dashboard. At this stage I was also looking at the data and exploring ways in which I can produce more insights and findings from it.
![[Pasted image 20261205180433.png]]
Later on, I added some more cnarts.
![[Pasted image 20261206193746.png]]
At this stage I also had to go back and make some changes to the bronze and gold layers since some columns had wrong data types and a few contained forbidden characters.

I also created some calculated fields using SQL in Data Studio and polished the dashboard more.
![[Pasted image 20261206215025.png]]

Afterwards I added a second page

![[Pasted image 20261206215548.png]]

I didn't document this process in detail for the first two pages but for the last page I am explaining how I created these charts. First I started by creating calculated fields for the measures that I need but they are not present in the original gold delta table. For example, here is one of the calculated fields I created.
![[Pasted image 20261206220616.png]]
In the end, I finished up polishing all the dashboards and this is the final result:
![[Pasted image 20261207205938.png]]
![[Pasted image 20261207210002.png]]
![[Pasted image 20261207210600.png]]

-------------------------------------------------- The End -------------------------------------------------