Step 1: Create an App Service in azure portal

![image](https://github.com/user-attachments/assets/aaf1953b-da1c-441a-8758-690b1f85eae9)

Step 2: Name the web app and create it in a resource group

![image](https://github.com/user-attachments/assets/7a9c989f-da1c-40c4-84ed-a2cb90ffa5f4)

Step 3: After clicking on review+create, it will take some time to create. After that it will show the below image.

![image](https://github.com/user-attachments/assets/e673c405-0b46-4c03-bf65-9d2e6c55c5a0)

Step 4: After going to the resource, click on Download publish profile, it will display basic authentication is disabled 

![image](https://github.com/user-attachments/assets/ddb8b487-e739-4ec2-9469-dfd471fc4940)

Step 5: To enable basic authentication, we have to go under Settings>Configuration and you have to on the FTP Basic Auth Publishing Credentials

![image](https://github.com/user-attachments/assets/f8d03051-b92f-4ede-befd-7d1150f7afe9)

Step 6:  Click on Download publish profile again, it will download this time, it not try refresh the tab and try again

![image](https://github.com/user-attachments/assets/f01c30c3-659f-47e0-b247-ef25f6709e07)

Step 7: Now go to github and locate the repo you want to deploy and click on settings

![image](https://github.com/user-attachments/assets/70e0554d-2ca2-469d-b14e-bae307267503)

Step 8: Click on New Repository Secret and give a name and paste text from downloaded file

![image](https://github.com/user-attachments/assets/7ac618bf-9ea6-437e-8a1b-ec7e75a50f71)

Step 9: Create a .github/workflows/deploy.yml file in your repo.

![image](https://github.com/user-attachments/assets/cde28bca-b667-477d-9989-aae6fcde7c05)
    
Step 10: We have to write an YAML file 

![image](https://github.com/user-attachments/assets/51889c7d-aab4-46f8-88cc-be107da16d56)

Step 11: Then automatically workflow runs, you can check that in Actions