This guide provides a step-by-step process to deploy an ASP.NET MVC application using GitHub Actions. It covers setting up an Azure App Service, configuring GitHub repository secrets, creating a deployment workflow, and ensuring a successful deployment.

Follow the steps below to deploy your project:

---

### **Step 1: Create an App Service in the Azure Portal**  

![image](https://github.com/user-attachments/assets/aaf1953b-da1c-441a-8758-690b1f85eae9)  

---

### **Step 2: Name the Web App and Assign It to a Resource Group**  

![image](https://github.com/user-attachments/assets/7a9c989f-da1c-40c4-84ed-a2cb90ffa5f4)  

---

### **Step 3: Review and Create the Web App**  
- After clicking on **Review + Create**, it will take some time to complete the deployment.  
- Once the deployment is finished, you will see the following screen:  

![image](https://github.com/user-attachments/assets/e673c405-0b46-4c03-bf65-9d2e6c55c5a0)  

---

### **Step 4: Download the Publish Profile**  
- After navigating to the resource, click on **Download Publish Profile**.  
- If you see a message stating that **Basic Authentication is disabled**, follow the next step.  

![image](https://github.com/user-attachments/assets/ddb8b487-e739-4ec2-9469-dfd471fc4940)  

---

### **Step 5: Enable Basic Authentication**  
- Go to **Settings > Configuration** and enable **FTP Basic Authentication Publishing Credentials**.  

![image](https://github.com/user-attachments/assets/f8d03051-b92f-4ede-befd-7d1150f7afe9)  

---

### **Step 6: Download the Publish Profile Again**  
- Click **Download Publish Profile** once more.  
- If the download does not start, try refreshing the page and retrying.  

![image](https://github.com/user-attachments/assets/f01c30c3-659f-47e0-b247-ef25f6709e07)  

---

### **Step 7: Add the Publish Profile to GitHub Secrets**  
- Navigate to your **GitHub repository** and click on **Settings**.  

![image](https://github.com/user-attachments/assets/70e0554d-2ca2-469d-b14e-bae307267503)  

---

### **Step 8: Create a New GitHub Secret**  
- Click on **New Repository Secret**.  
- Enter a name (e.g., `AZURE_PUBLISH_PROFILE`).  
- Paste the content from the downloaded publish profile file.  

![image](https://github.com/user-attachments/assets/7ac618bf-9ea6-437e-8a1b-ec7e75a50f71)  

---

### **Step 9: Create a GitHub Actions Workflow File**  
- Inside your repository, navigate to `.github/workflows/` and create a file named `deploy.yml`.  

![image](https://github.com/user-attachments/assets/cde28bca-b667-477d-9989-aae6fcde7c05)  

---

### **Step 10: Write the YAML File for CI/CD Deployment**  
- Define the workflow in `deploy.yml` as shown below:  

![image](https://github.com/user-attachments/assets/51889c7d-aab4-46f8-88cc-be107da16d56)  

---

### **Step 11: Trigger the GitHub Actions Workflow**  
- The workflow will automatically run when you push changes to the repository.  
- You can monitor the progress under the **Actions** tab in GitHub.  

![image](https://github.com/user-attachments/assets/876c018c-1f08-4e43-9270-03c993a907c2)  

---

### **Step 12: Verify Deployment in Azure**  
- After a successful build and deployment, navigate to your **App Service** in Azure.  
- Click on **Browse** to access your deployed application.  

![image](https://github.com/user-attachments/assets/0daff305-42ec-40f8-b9e5-5e75f4904992)  

---
