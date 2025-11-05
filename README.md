<a name="readme-top"></a>

# 

the graphs below are screenshots from the jupyter notebook:

![p](https://github.com/bell-kevin/cs6705awsEMRflightData/blob/main/Screenshot%202025-11-04%20184508.png)


![p](https://github.com/bell-kevin/cs6705awsEMRflightData/blob/main/Screenshot%202025-11-04%20184447.png)


![p](https://github.com/bell-kevin/cs6705awsEMRflightData/blob/main/Screenshot%202025-11-04%20184434.png)


![p](https://github.com/bell-kevin/cs6705awsEMRflightData/blob/main/Screenshot%202025-11-04%20184415.png)


Skip To Content
Dashboard

    Kevin Bell
    Account

Dashboard
Courses
Calendar
Inbox
History
Kaltura
My Media

    Help


      


    CS 6705 ONL Fall 2025 23130Assignments📝 EMR & Athena Hands-on

Fall 2025

    Home
    Announcements
    Assignments
    Discussions
    Grades
    7
    People
    Pages
    Files
    Syllabus
    Quizzes
    Secure Exam Proctor
    Modules
    BigBlueButton
    Collaborations
    Chat
    Starfish
    Student Resources
    Course Evaluations
    Zoom
    Lucid (Whiteboard)
    VitalSource Course Materials
    Simple Syllabus
    Honorlock

📝 EMR & Athena Hands-on
📝 EMR & Athena Hands-on
Due: Tue Nov 4, 2025 11:59pmDue: Tue Nov 4, 2025 11:59pm
Ungraded, 100 Possible Points100 Points Possible
Attempt
In Progress
NEXT UP: Submit Assignment
Unlimited Attempts Allowed
📜 | Purpose

This assignment gives you an opportunity to combine several tools we've introduced to create a data processing pipeline using AWS services. You’ll deploy an EMR cluster, process and transform data using AWS Glue, and query data using Athena.
🎯 | Goals:

By the end of this assignment, you should be able to:

    Deploy and configure a Glue Crawler and Glue ETL Job
    Query data using AWS Athena
    Deploy and use an interactive EMR cluster with Jupyter notebooks running on EC2 backed architecture
    Analyze and visualize flight delay data
    Reflect on architectural decisions and real-world questions that data can answer

 
📝 | Requirements:

Steps:

    ⚠ Ensure your region is set to Oregon (us-west-2). The lab will not work otherwise as your permissions are region-locked.
    Create a Glue Data Catalog Database to store crawler schema in
    Create a crawler to scan flight data
    Run the crawler
    Create an S3 Bucket to store results in
    Upload a file named "bootstrap.sh". The contents are below in the S3 section.
    Add permissions so your GlueCrawler role has access to your S3 Bucket.
    Ensure Crawl job completed successfully (should show one table created)
    Create ETL Job (ensure run succeeded before continuing)
    Create EMR Cluster (ensure cluster is in the "waiting" state before continuing)
    Create Studio & Workspace (this is your notebook)
    Use Amazon Athena to answer these questions:
        Which airline had the largest number of flights leaving SLC?
        Which airline had the largest delay leaving SLC, and what was it?
        What is the median delay by carrier for flights arriving in LAX?
            Hint:  approx_percentile may be helpful here.
        How does the median delay differ from the average?
        Which specific aircraft (identified by their tail number) causes significant delay ( > 30 minutes) more frequently than others? How can you identify them?
    Create Notebook
    Utilize the Notebook to do some analysis on the flight data that you just brought over. 
        How many airlines are there in the dataset? 
        Chart the number of flights leaving SLC by the carrier
        Visualize the delays you discovered in your Athena analysis.
        For the delays, compare the delays based on the type of delay. e.g. weather delay, carrier delay, security_delay, late_aircraft_delay, etc.
    Suggest three additional questions you could ask if you were to do an analysis of this data.

 
📤 | Submit

    Summary Document (.pdf or .docx)

        Your SQL queries and brief explanations

        Screenshots of Athena results

        Three additional questions you’d explore

    Your Jupyter Notebook (.ipynb)

 
🛠️ Configuration Information:

Glue Data Crawler Database:

    Name: flight

 

Glue Crawler:

    Name: flight-crawler
    Data Source:
        s3 path: s3://crawler-public-us-east-1/flight/2016/csv
    IAM Role:
        Create a new IAM Role with the Name: AWSGlueServiceRole-Crawler
     Database (create new if you didn't create in the previous step):
        Name: flight
    Table name prefix: flight
    Frequency: On Demand

 

S3 Bucket:

    Name: wsu-homework-bucket-XXXXXX where the XXXXXX's are some random value
    Region: Oregon
    bootstrap.sh contents:

    #!/bin/bash
    sudo pip3 install -U pandas matplotlib

    Get the ARN of the role you created earlier (IAM->Roles->AWSGlueServiceRole-Crawler).
    In your S3 Bucket, Edit the Bucket Policy to the following. Make sure to swap your ARN, for the [YOUR_GLUE_ROLE_ARN], and the name of your bucket (note: twice) for <YOUR_BUCKET_NAME> from the template.

    {
        "Version": "2012-10-17",
        "Statement": [
            {
                "Sid": "AllowGlueServiceToAccessBucket",
                "Effect": "Allow",
                "Principal": {
                    "AWS": "<YOUR_GLUE_ROLE_ARN>" 
                },
                "Action": [
                    "s3:GetObject",
                    "s3:ListBucket",
                    "s3:PutObject"
                ],
                "Resource": [
                    "arn:aws:s3:::<YOUR_BUCKET_NAME>",
                    "arn:aws:s3:::<YOUR_BUCKET_NAME>/*"
                ]
            }
        ]
    }

 

AWS Glue ETL Job:

    Type: Visual a Source and a target
    Source: Data Catalog
        Database: flight
        Table: flightcsv
    Add a Transform: Transform - Change Schema
        Drop wheels_on, wheels_off
    Target: Amazon S3
        Format: Parquet
        Compression: gzip
        Target Location: s3://<s3 bucket you created>/processed/flightdata
        Data Catalog Update Options: Create a table & update schema
            Database: flight
            Table: flight_processed
        Partition Key: month, origin
    Job Details:
        Name: flightETL
        Script filename: flightETL.py

 

Cluster Details -> Amazon EMR running on Amazon EC2

    Step 1: Name and applications
        Cluster Name: EMR Lab
        Choose "Spark Interactive"
        Ensure you have selected the following packages only: Hadoop, Hive, JupyterEnterpriseGateway, Spark, Livy
        Leave everything else at their default states.
    Step 2: Cluster Configuration
        Uniform Instance Groups
        Instance Type: m5.xlarge
        ⚠ Task node: Remove Instance Group
    Step 3: Cluster scaling and provisioning
        Set cluster size manually.
        Core Instances: 1
    Step 4: Networking
        VPC: Lab VPC
        Subnet: Either of your private subnets
        Security groups should be left to the default ElasticMapReduce settings.
    Step 5: Cluster termination and node replacement
        ⚠⚠ Ensure automatically terminate is enabled, and set to 1 hour.⚠⚠ 
        Ensure that "Use termination protection" is unchecked
    Step 6: Bootstrap actions
        Name: bootstrap_script
        S3 URL: s3://<s3 bucket you created>/bootstrap.sh
    Step  8:Identity and Access Management
        Amazon EMR service role -- Existing Role: EMR_DefaultRole
        EC2 Instance profile -- existing profile: EMC_EC2_DefaultRole
    ⚠ Important note: In the future if you need to re-provision a cluster, clone the cluster to duplicate the settings.

Studio:

    Setup Options: Custom
    Name: Studio
    Change the s3 location to your homework bucket, using a folder called /studio.
    Service Role: EMR_Studio_Service_role
    Networking: Change the VPC and subnets to match where you deployed your cluster. Ensure the subnet checked is your private subnet

 

Notebook:

    Type: PySpark
    Name: EMR_Lab
    Compute: EMR on EC2 Cluster -> Choose the cluster you previously deployed (select the cluster you deployed previously)
        ⚠ Important note: In the future if you need to re-provision a cluster, you'll need to edit the notebook each time and select the new cluster.
    AWS Service Role: EMR_Notebooks_DefaultRole
    ⚠ Important note: Once the notebook is created, there may be a warning under repositories. You can safely ignore this error message.
    When running, use the Kernel pyspark

Python helps:

    Loading a dataframe from spark: df = spark.read.parquet('<s3://bucket/path>')
        You can copy the URI from the S3 console if that helps.
    Examine the schema: df.printSchema()
    Generating a sample chart in matplotlib:

    flights_out = df.where(df.origin=='SLC').groupBy('carrier').count().orderBy('carrier').toPandas()

    import matplotlib.pyplot as plt
            plt.clf()
    flights_out.plot(kind='bar',
                                x='carrier',
                                y='count',
                                rot=70,
                                color='#bc5090',
                                legend=None,
                                figsize=(8, 6))
    plt.xticks(range(0,len(flights_out.carrier)), flights_out.carrier)
    plt.title('Number of flights leaving SLC')
    plt.xlabel('Carrier')
    plt.ylabel('Flight Count')
    plt.xlabel('Carrier')
    plt.ylabel('Flight Count')

    %matplot plt

Choose a submission type
Uploaded files	File Name			
EMR_Lab_S...(1).ipynbEMR_Lab_Starter(1).ipynb		
screensho...nBell.pdfscreenshotsEMRkevinBell.pdf		
kevinBell...eries.pdfkevinBellSqLqueries.pdf		
Drag a file here, or click to select a file to uploadDrag a file here, orChoose a file to uploadFile permitted: PDF, DOC, DOCX, IPYNB
or
 
Alternative formats


--------------------------------------------------------------------------------------------------------------------------
== We're Using GitHub Under Protest ==

This project is currently hosted on GitHub.  This is not ideal; GitHub is a
proprietary, trade-secret system that is not Free and Open Souce Software
(FOSS).  We are deeply concerned about using a proprietary system like GitHub
to develop our FOSS project. I have a [website](https://bellKevin.me) where the
project contributors are actively discussing how we can move away from GitHub
in the long term.  We urge you to read about the [Give up GitHub](https://GiveUpGitHub.org) campaign 
from [the Software Freedom Conservancy](https://sfconservancy.org) to understand some of the reasons why GitHub is not 
a good place to host FOSS projects.

If you are a contributor who personally has already quit using GitHub, please
email me at **bellKevin@pm.me** for how to send us contributions without
using GitHub directly.

Any use of this project's code by GitHub Copilot, past or present, is done
without our permission.  We do not consent to GitHub's use of this project's
code in Copilot.

![Logo of the GiveUpGitHub campaign](https://sfconservancy.org/img/GiveUpGitHub.png)

<p align="right"><a href="#readme-top">back to top</a></p>
