Hi all Today i created 2048 game application using EKS Cluster. (Date: 27/06/2026) 

I will attach what i did one by one.

1. prerequisites: 

kubectl – A command line tool for working with Kubernetes clusters. For more information, see Installing or updating kubectl.

eksctl – A command line tool for working with EKS clusters that automates many individual tasks. For more information, see Installing or updating.

AWS CLI – A command line tool for working with AWS services, including Amazon EKS. For more information, see Installing, updating, and uninstalling the AWS CLI in the AWS Command Line Interface User Guide. After installing the AWS CLI, we recommend that you also configure it. For more information, see Quick configuration with aws configure in the AWS Command Line Interface User Guide.

2. Setting up your AWS Environment for EKS

Use "aws configure" command to add your AWS access key, Password, Region. 

3. Create Fargate profile:

-  Using farget profile to instruct Amazon EKS (Elastic Kubernetes Service) on which Kubernetes pods should be deployed onto the serverless Fargate compute engine instead of traditional EC2 worker nodes.

Commands : eksctl create fargateprofile \ --cluster eks-cluster \ --region us-east-1 \ --name alb-sample-app \ --namespace game-2048

Check if the Cluster is created. 

4. Deploy the deployment, service and Ingress

Command: kubectl apply -f https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.5.4/docs/examples/2048/2048_full.yaml

Once you enter this command the pods will be created in the cluster.

4.1. If you want to check if the container is Up & Running inside pod use this command.
 
 - Commends: kubectl get pods -n game-2048 

4.2. If you want to check if the service is created means use this command.
 
 - Command: kubectl get svc -n game-2048

4.3. If you want to check if the Ingress is created means use this command. 

  - Command: kubectl get ingress -n game-2048

If you check here address will not be creted for that you need to add ALB for this application.

5. Configure IAM OIDC provider 

 - Now we will create the OIDC Policy. Why because before adding ALB we need to add OIDC for access the ALB.
 
Commands: eksctl utils associate-iam-oidc-provider --cluster $cluster_name --approve

6. Now going to Configure ALB_Controller

6.1. Download IAM policy

- Commands: curl -O https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.11.0/docs/install/iam_policy.json

6.2. Create IAM Policy

- Commands: aws iam create-policy \ --policy-name AWSLoadBalancerControllerIAMPolicy \ --policy-document file://iam_policy.json

6.3. Create IAM Role

 - Commands: eksctl create iamserviceaccount \ --cluster=<your-cluster-name> \ --namespace=kube-system \ --name=aws-load-balancer-controller \ --role-name AmazonEKSLoadBalancerControllerRole \ --attach-policy-arn=arn:aws:iam::<your-aws-account-id>:policy/AWSLoadBalancerControllerIAMPolicy \ --approve
 
7. Deploy ALB controller

7.1. Add helm repo

- Commands: helm repo add eks https://aws.github.io/eks-charts

7.2. Update the repo 

- Commands: helm repo update eks

7.3. Install aws-load-balancer-controller

- Commands: helm install aws-load-balancer-controller eks/aws-load-balancer-controller -n kube-system \
  --set clusterName=<your-cluster-name> \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller \
  --set region=<your-region> \
  --set vpcId=<your-vpc-id>

7.4. Verify that the deployments are running.

- Commands: kubectl get deployment -n kube-system aws-load-balancer-controller 

Finally it is Done. Now you can able to see Load Balance will be created on your AWS Console. Now you can able to see that address. Now you can access your application in the internet. 

8. Delete the cluster.
 
 - If you are done with you Hands-on learning, Please delete the Cluster are you will be charged by AWS 
 
 -- Command: eksctl delete cluster --name demo-cluster --region us-east-1

------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ 

If you want to try this project by your own, I will attach the resource. 

- Watch Abhishek.Veeramalla's YouTube channel this video on Project playlist. 

 -- YouTube Link - https://youtu.be/RRCrY12VY_s?si=QAg0W1MimgJjC7p5

 -- GithHub Repro - https://github.com/iam-veeramalla/aws-devops-zero-to-hero/tree/main/day-22 
