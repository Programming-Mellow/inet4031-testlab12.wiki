## The Goal
Similar to other labs, you will create a collaborative document with your group to submit your individual work altogether. Throughout this lab, we will expect the following submissions (which will be pointed out throughout the lab):
* Answers to the questions listed throughout this lab which showcases understanding of Docker and its purpose
* A screenshot showing that `docker compose ps` brings up that the `db` and `app` are healthy
* A screenshot where the ticket system dashboard is open and works properly in your browser at `http://<your-VM-IP>:80`, showing the green "API healthy" indicator and at least two tickets
* A screenshot of your CLI showing `curl http://localhost:80/health` returning `{"database": "connected","status": "healthy"}`
* The full output of `./check-lab.sh` with all checks passing

***

You have a working Ubuntu Server VM. Now you are going to deploy a real, multi-service application on it using Docker and Docker Compose. The application you're going to be containerizing is a simple IT ticket dashboard that has a description, status, and timestamp.

You will containerize three components that you already know from earlier labs:
- Apache2    : acts as a reverse proxy, the only service exposed to the outside
- Flask      : a Python web API that handles application logic
- MariaDB    : a relational database that stores application data

As you know from previous lectures and labs, Apache is used as a service to serve a website. In this lab, it serves the same purpose but instead of hosting files from /var/www/html, it's acting as a reverse proxy. A reverse proxy is essentially a traffic cop that sits at the front door (port 80 in this case) and decides where to send each request. If you're familiar with AWS or cloud platforms in general, it's similar to how a load balancer operates.

When a request comes in for /api/tickets, Apache doesn't handle it. Instead, it forwards it to Flask. The browser never talks to Flask directly. From the outside, it looks like Apache is doing everything, but it's quietly handing off the work.

Essentially, Apache isn't running application logic here, but rather receiving and redirecting traffic.

Take a look at the `flask-app.conf` file in `apache/` later on, you will see how the forwarding rules are defined.

***

The application code is already written for you. Your job is to containerize it, wire it together with Docker Compose, and verify that it runs correctly.

**Before we begin the lab, think about these questions first and write your answers into your group's doc.**
> - What order do these three services need to start in? Can Apache come up before Flask is ready? Can Flask connect to MariaDB before it finishes initializing?
> - What is the difference between a container that is "running" and a container that is "healthy?"

## Getting Started

First, we will set up the Remote-SSH extension into VSCode. If you haven't already, please install VSCode onto your computer [here](https://code.visualstudio.com/download).

Hover to the extensions icon on the sidebar in VSCode and click it to navigate to the extensions page.

<img width="1200" height="800" alt="image" src="https://github.com/user-attachments/assets/8e66993e-b4e8-44bd-8f90-402af2ace5ce" />

***

Search up "Remote - SSH" and you should see an extension made by Microsoft with 33 million installs. Install it and wait for it to complete.

<img width="1202" height="800" alt="image2" src="https://github.com/user-attachments/assets/c5f2f790-56fb-49fb-af2a-a9425198f3f0" />

***

In the bottom left corner of the VSCode window, you should see two arrows facing each other. Click it and you should be presented a menu.

<img width="1202" height="800" alt="image3" src="https://github.com/user-attachments/assets/d09c79a5-6a81-4c6b-a093-a1a1006a7426" />

***

Click "Connect to Host..." and input your VM's IP address as you normally would when you SSH via your CLI (command line interface).

<img width="1202" height="800" alt="image" src="https://github.com/user-attachments/assets/2decd790-ec63-48db-a801-21286f12dff2" />

***

After connecting successfully, you should see in the bottom left corner your VM's IP address. From here, I would recommend opening your home directory folder by using the **"Open Folder"** button so it is displayed in your VSCode window and opening a new terminal instance by using the tabs on the top left corner of your VSCode Window.

<img width="1200" height="800" alt="image" src="https://github.com/user-attachments/assets/9787e27c-0eb6-44e7-97e9-fa0cbb6d558c" />

***

Make sure that you're in your home directory `(/home/username)` by running the `pwd` command in your terminal.

Clone this repository and navigate into it.
```bash
git clone https://github.com/Programming-Mellow/inet4031-testlab12.git
cd inet4031-testlab12
```

Install Docker by following the guide [here](https://docs.docker.com/engine/install/ubuntu/).

Afterwards, verify that Docker and Docker Compose are installed on your VM:
```bash
docker --version
docker compose version
```

Add your user to the docker group so you can run Docker commands without sudo:
```bash
sudo usermod -aG docker $USER
newgrp docker
```
_Note: if you skip this step, Docker commands will silently fail with a permission denied error and the check script will report false failures._

The first command adds you to the group permanently. The second applies it to your current terminal session immediately without requiring a full logout. If you open a new terminal later, the group will already be active.

To ensure this change remains permanent, exit your VM instance by typing in the command into your CLI:
```bash
exit
```

Close out of the VSCode window then open it back up. Sign back into your VM in VSCode. After you log back in, run the following command in your CLI:
```bash
groups
```

You should see "docker" in the output. 

**Attach a screenshot into your document of your successful run of the command listed below:**
```bash
sudo docker run hello-world
```

It should look something like this:
```bash
Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/
```

**Let's move onto the exciting part of this lab now!**