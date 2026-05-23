# Mini Project - Introduction to Kustomize

## Project: Introduction to Configuration Management in Kubernetes with Kustomize.

### Introduction.

This Project is tailored to provide you with hands-on experience and a deep understanding of how Kustomize revolutionizes managing configurations in Kubernetes environments. As Kubernetes continues to be a dominant force in the cloud-native ecosystem, mastering tools like Kustomize becomes essentials. This Project will guide you from the basic concepts of Kubernetes configurations to the advanced functionalities of Kustomize, equipping you with skills that are highly sought after in today's tech landscape.


Why is this relevant?

House analogy visualized.


Imagine building a house. This process involves various stages, from laying the foundation to the final touches. In this analogy, Kubernetes is the foundation and structure of the house, while Kustomize is like interior design tool that allows you to customize each room according to specific needs without altering the underlying structure. Just as interior design transforms a generic structure into a functional and personalized space, kustomize transforms basic kubernetes setups into tailored environments that suit specific application requirements.


This Project is crucial for learners because it's not just about learning the 'what' but also the 'how' and 'why' of configuration management in kubernetes. It empowers you to manage applications in Kubernetes with precision and flexibility, a skill that's invaluable for anyone looking to excel in the evolving landscape of cloud-native technologies.


## Pre-requisites

### Technical Prerequisites for the Kustomize project.
To successfully complete this project on Configuration Management in Kubernetes using Kustomize, the following technical prerequisites are necessary. Each item includes a brief description and relevant links for installation and documentation.

1. **Basic Understanding of Kubernetes.**

    - Description: Familiarity with Kubernetes concepts like pods, deployments, services, etc.

    - Resource: [Kubernetes Basics](https://kubernetes.io/docs/tutorials/kubernetes-basics/)

2. Docker Installation
    - Description: Docker is required to run containers, which is fundamental for Kubernetes environments.
    - Installation Guide: [Install Docker](https://docs.docker.com/get-started/get-docker/)
    - Documentation: [Docker Documentation](https://docs.docker.com/)


3. Kubernetes Command-Line Tool(kubectl)
    - Description: Essential for managing kubernetes clusters.
    - Installation Guide: [Install and Set Up kubectl](https://kubernetes.io/docs/tasks/tools/)
    - Documentation:[kubectl Overview](https://kubernetes.io/docs/reference/kubectl/)


4. Minikube
    - Description: Minikube runs a single-node kubernetes cluster on your personal computer (including windows, macOS, and Linux PCs) for users looking to try out kubernetes or develop with it day-to-day.
    - Installing Guide: [Installing Minikube](https://minikube.sigs.k8s.io/docs/start/?arch=%2Fwindows%2Fx86-64%2Fstable%2F.exe+download)
    - Documentation: [Minikube Documentation](https://minikube.sigs.k8s.io/docs/)

5. Kustomize.
    - Description: Kustomize is a tool for customizing kubernetes configurations. It's integrated with kubectl from v1.14.
    - Installation Guide: [Install kustomize](https://kubectl.docs.kubernetes.io/installation/kustomize/)
    - Documentation: [Kustomize GitHub Repository](https://github.com/kubernetes-sigs/kustomize)

6. A Code Editor
    - Description: Any text editor for writing and editing YAML files. Popular choices include Visual Studio Code, Atom, or Sublime Text.
    - Recommended Editor: [Visual Studio Code](https://code.visualstudio.com/)
    - Extensions: Kubernetes and YAML extensions for ease of use.


7. Internet Connection.
    - Description: Required for downloading necessary tools and accessing documentation.


8. A GitHub Account (Optional)
    - Description: Useful for storing and versioning your configurations.
    - Sign Up: [GitHub](https://github.com/)


9. A Computer with Adequate Resources
    Description: Ensure your computer has sufficient memory and CPU resources, as Kubernetes can be resource-intensive. A minimum of 8GB RAM and 2 CPU cores is recommended for smooth operation.


Lesson 1.1: Understanding Kubernetes Configuration.

**Objective:** Familiarize with Kubernetes objects and configuration.

Tasks and Detailed Steps:

1. Explore Kubernetes Documentation:

    - Visit the [Kubernetes Objects Overview](https://kubernetes.io/docs/concepts/overview/working-with-objects/)
    - Read about Pods, Deployments, Services, and ConfigMaps.


2. Write a Sample Pod YAML File:
    - Create a file named `mypod.yaml`.
    - Insert the following content:

```
apiVersion: v1
kind: Pod
metadata:
  name: mypod
spec:
  containers:
  - name: mycontainer
    image: nginx
```

- Explanation: This file defines a Kubernetes Pod named `mypod` with a single container running the NGINX image.

3. Discussion:
    - Reflect on the Importance of managing these configurations consistently, especially as the scale and complexity of the environment grow.


**Lesson 1.2: Introduction to Kustomize.**
**Objective:** Understand Kustomize's role in Kubernetes.

**Tasks and Detailed Steps:**
   1. Learn About Kustomize:
      - Watch a beginner-friendly video and read an article about Kustomize. Recommended: [Introduction to Kustomize.](https://kubectl.docs.kubernetes.io/guides/introduction/kustomize/).
      - Key points to understand: Kustomize allows for managing Kubernetes objects with a declarative approach and helps in maintaining multiple environment with ease.

**Lesson 1.3: Setting Up the Environment**
**Objective:** Install Kustomize and set up a basic Kubernetes cluster using Minikube.

### Task 1: Install Kustomize.

Kustomize is a tool that allows you to customize raw, template-free YAML files for multiple purposes, essential in Kubernetes deployments.

**Detailed Steps for Linux:**

1. Visit the Kustomize GitHub Release Page:
    - Open your web browser and go to the [Kustomize GithUb Releases](https://github.com/kubernetes-sigs/kustomize/releases)

    ![The Image shows the kustomize GitHub Release on a browser](image/kustomize-github-release1.png)

    ![The Image shows the kustomize GitHub Release on a browser](image/kustomize-github-release2.png)

    ![The Image shows the kustomize GitHub Release on a browser](image/kustomize-github-release3.png)


2. Select the Appropriate Version:
    - Choose the version that is suitable for your Linux operating system.
    - Look for a file that ends with `linux_amd64.tar.gz`.

    ![The Image shows linux version of kustomize](image/linux-version.png)

3. Download the tar.gz File:

    - Click on the link for the `linux_amd64.tar.gz` file for download it.

    ![The Image shows the kustomize version](image/kustomize-file.png)

     
        `kustomize_v5.8.1_windows_amd64.zip` 

4. Open Terminal:
    - Open your terminal application.

    ![Open Terminal application](image/)

5. Navigate to the Download Directory:

    - Use the `cd` command to navigate to the directory to the directory where the downloaded file is located.

    - Example: `cd ~/Downloads`

    ![Download file](image/download-file.png)

    This Particular file below is for windows.

    ![The window download file](image/download-window-file.png)

6. Extract the File:
    - Run the command: `tar xzf kustomize_vX.Y.Z_linux_amd64.tar.gz` or `unzip kustomize_v5.8.1_windows_amd64.zip` , replacing `x.y.z with the version number you downloaded.
    - This command will extract the kustomize executable.

    ![The Image shows the extraction of kustomize for windows](image/unzip-kustomize-window.png)

7. Move Kustomize to your PATH:
    - Move the extracted `kustomize` file to a directory in your PATH for easy access. The ` /usr/local/bin` directory is a command choice.
    - Run: `sudo mv kustomize /usr/local/bin`

    If you are using window follow the steps below.

    If you run this command  `mv kustomize.exe /c/Windows/System32/`  and encounter permission denied like the Image below

    ![the Image shows mv of kustomize file](image/mv-kustomize.png)

    Then, Open GitBash as an administrator

    
8. Check Kustomize Installation:

    - Verify the installation by typing `kustomize version` in the terminal. 
    - You should see the version of kustomize displayed.

    ![The Image shows the kustomize version](image/kustomize-version.png)

Sometimes you might run the command above and encounter Path errors, simple run the error below to check the installation.

`C:\tools\kustomize.exe version`

### Task 2: Set Up a Mini Kubernetes Cluster with Minikube

    Minikube is a tool that runs a single-node Kubernetes cluster locally on your machine, ideal for learning and testing purposes.

    Detailed Steps:
1. Install Minikube:
    - Visit the [Minikube start](https://minikube.sigs.k8s.io/docs/start/?arch=%2Fwindows%2Fx86-64%2Fstable%2F.exe+download) Page

    ![The Image shows the minikube installation link](image/minikube-installation.png)
    
    - Follow the detailed instructions provided for your specific operating system (Linux, macOS, or Windows).

        - I'm going to install the Minikube on my windows system, follow the steps below: If you have already installed `chocolatey package manager` on your system, then `run` `choco install minikube` 

I have It already running on my system.

![The Image below is the minikube installation](image/chocolatey-minikube-installation.png)


2. Start Minikube:

    - Open your terminal.
    - Run the command: `minikube start`
    - This command initializes a local Kubernetes cluster.

At this point, I ran minikube start, then It failed, below is the image.

![The Image is the minikube start failure](image/minikube-error1.png)

![The Image is the minikube start failure](image/minikube-error2.png)

At this Point I need to `delete minikube` It's unable to allocate 4000 MB of RAM. my Minikube VM tried to reserve: Memory=4000MB. Unfortunately my computer did not have enough free RAM available for `Hyper-V`.

  - I need to run `minikube delete` and wait for cleanup.

![The Image shows the minikube delete](image/minikube-delete.png)


  - Then start with smaller resources:

`minikube start --memory=2000 --cpus=2` If It's still failing then go lower `minikube start --memory=1500 --cpus=1`

At this point since I have `Docker Desktop` installed, probably I do not need "Hyper-V" anymore for Minikube.

Before running this command below, I have to start `Docker Desktop` on my local computer.

Run: `minikube start --driver=docker`

![The Image shows the minikube start](image/minikube-start.png)

This bypasses most Hyper-V problems entirely.

3. Verify Minikube Installation:

    - Once Minikube starts, verify the cluster is up and running with the command: `kubectl get nodes`.
    - This should list the nodes in your cluster, which in this case, will be a single node managed by Minikube.
 ![ The Image shows the minikube cluster created](image/kubectl-get-nodes.png)

# Verification Task

1. Check Kustomize Version:
    - Run `kustomize version` in the terminal. Ensure that it displays the installed version without errors.

![This shows the kustomize version ](image/kustomize-version.png)

2. Check kubectl Version:

    - Run `kubectl version` to ensure that kubectl is properly installed and can communicate with the Minikube cluster.

![The Image shows the kubectl version](image/kubectl-version.png)

**Conclusion:** Upon completing these tasks, you will have successfully installed kustomize and set up a basic kubernetes cluster using Minikube. These are essential first steps in exploring Kubernetes and learning how to manage its configurations effectively with kustomize.


For more in-depth learning, students can refer to the [kustomize Github Repository](https://github.com/kubernetes-sigs/kustomize). and the official [kubernetes Documentation](https://kubernetes.io/docs/home/)

   


