## Task Solution to the below task items;
- [ ] Create a VPC with 2 Private subnets
- [ ] Configure Routes and configure SG’s
- [ ] Create EFS with One-Zone ( It will be deployed only on single AZ - use the last AZ of your chosen region)
- [ ] Create EKS Cluster Version 1.35 and EFS Driver Controller ( the driver should be deployed within the Iac )
- [ ] The cluster should run 2 worker Node Groups in Different AZ’s, each groups with 1 instance
- [ ] Create an application in your favourite programming language ( Python, JS, GO, etc…) and deploy it via ArgoCD ( With Only 1 replica ) - The application should retrieve a config file from the EFS and print the version of the log file in the Web
- [ ] Use applicationSets structure in Argo cd ( and use those folders: environment, base )
- [ ] Let some autoscaler determine how many instances needed for your app, and what are the right size for your application. ( In general you can find that you have worker group with Zero Instances)
- [ ] Create a dynamic provisioner that would bound automatically PVC’s to PV’s when some pod will be deployed ( ensure that you pointing on the right StorageClass of the EFS )
- [ ] Create another simple application and wrap it with HELM, the application should store logs on a PVC ( create the application that would create new logs files on the EFS each 5 minutes with size max 5MB)
- [ ] Deploy the simple app. Now you should change the code of the first application that will have access to the same PVC created and print the versions of the files that stored there every 20 seconds

Phase 2:
- [ ] Store all of your code in Git repo
- [ ] MAKE SURE THAT ALL YOUR INFRASTRUCTURE AND ARGO APPLICATIONS ARE IN Terraform / Terragrunt form
- [ ] Optional: Create CodePipeline or ( Jenkins on EC2 ) to deploy updated version of the Docker container and helm of your simple app
- [ ] Provide GitHub repo with the tf or files and ReadME.md which describe the process 

## Below were the steps taken fulfil the request above

* 1.0 - Created VPC, EFS, EKS, StorageClass and setup ArgoCD - resources located [here](https://github.com/devqx/commit-terraform)
* 2.0 - Created Helm Charts for the simple apps, helm charts located [here](https://github.com/devqx/commit-helm-charts)
* 3.0 - Created Reader App and dockerized it, resources located [here](https://github.com/devqx/commit-log-reader)
* 4.0 - Login to [ArgoCD](https://argocd.prod-commit-eks.com/) with password: 23nQ8EhbJDTdF7tW, username: admin to view apps