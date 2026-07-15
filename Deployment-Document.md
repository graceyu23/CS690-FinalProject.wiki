📥 How to Download and Run Mia's Hair Salon App

This document provides step-by-step instructions for deploying and launching the Customer Management System application on your local machine or in a cloud environment.


# 1. Deployment Prerequisites

Before you begin the deployment process, ensure your environment meets the following requirements:

.NET SDK (Version 10.0) installed – Required to build and run the source code locally.  [download link](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)

Good network connection.

A GitHub account – Required for accessing the repository and using the cloud environment.


# 2. Deployment Methods

## Method A: Local Deployment (Terminal)

Go to the release page:
[click to visit page](https://github.com/graceyu23/CS690-FinalProject/releases/tag/v3.0.0)
https://github.com/graceyu23/CS690-FinalProject/releases/tag/v3.0.0

Under "Assets", download the file "Source Code (zip)" for your operating system.

Extract (unzip) the downloaded file to a folder on your computer.

Open Terminal and navigate to the extracted folder:

`cd "path_to_folder"`

`cd CS690-FinalProject-3.0.0`

`cd FinalProject`

Run the following command in your terminal to start the program:

`dotnet run`


## Method B: Cloud Deployment (GitHub Codespaces)

Use this method if you want to deploy the application to a cloud environment without installing .NET SDK locally.

## Step 1: Access the Repository

Navigate to the repository page:
👉 https://github.com/graceyu23/cs690-FinalProject

## Step 2: Initialize the Cloud Environment

Quick Method: Press the . (period) key on your keyboard. This opens a web-based VS Code environment.
Alternate Method: Click the green "Code" button, select the "Codespaces" tab, and click "Create codespace on main".
Step 3: Launch the Application

Once the cloud environment loads, open the integrated terminal.

Navigate to the project directory:

`cd FinalProject` 

Start the application:

`dotnet run`

The application is now running in your browser-based terminal.

## 3. Deployment Verification

To confirm the application has deployed successfully, verify that the terminal displays the following startup menu:


=== Welcome ===

1. Customers
2. Services
3. Appointments
4. Stylists
5. Exit
Choice: 5