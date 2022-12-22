Once the prerequisites is set, you will create the docker file that is needed for the workshop. You will create Orders and products docker image and upload in docker hub/ACR as public repository and use them in our HELM Chart.

1. Create a folder named **helm-chart-istio-orders** in your D:\ drive

2. Create a folder named Chart inside D:\helm-chart-istio-orders folder. 

3. Open visual studio code and navigate to the Chart folder created

4. Make sure you install the Helm extension in the visual studio.
![helm-extension](https://user-images.githubusercontent.com/18460547/209088911-87e5b457-e3b5-4006-9df7-48862993db71.png)

5. Create a file called Chart.yaml (Upper case C, it is important, helm searches for the Chart.yaml). This file will have the charts details about the name version etc.

6. Copy the code to Chart.yaml from the gist [here](www.google.com)

7. Create a file called values.yaml, this file contains the value of the variables which is used in the templates of product and order microservices. Replace the image path with your docker registry name/ACR name.

8. Copy the code to values.yaml from the gist [here](www.google.com)

9. Create a folder called **templates **and also add one folder inside templates named orderapi in the templates folder created.

10. Your folder structure in the visual studio code should look like below.
![image]

11. Navigate to orderapi folder and create a file called deployment.yaml, this files captures the container name and replica count of orders api.

12. Copy the code from Gist [here]() to deployment.yaml

13. In the **orderapi** folder and create a file called service.yaml. This file contains the details to access the pods of orders api that is created by deployment.yaml. Service will get you the common IP for the replicaset that is created, which consists of multiple pods.

14. Copy the code from the Gist [here]() to service.yaml file.

15. In the **orderapi** folder and create a file called destinationrule.yaml

16. Copy the code from the Gist [here]() to destinationrule.yaml file.

17. In the **orderapi** folder and create a file called virtualservice.yaml

18. Copy the code from the Gist [here]() to virtualservice.yaml file.



