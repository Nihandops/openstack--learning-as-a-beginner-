
🖥️ Deploying OpenStack with DevStack on a Homelab

I successfully deployed OpenStack on my homelab using DevStack. Below is the step-by-step process to help beginners try it themselves.

🚀 Steps to Deploy
1️⃣ Set up Ubuntu VM

Created an Ubuntu 22.04 LTS virtual machine on VirtualBox.

Configured the network and assigned a static IP address.

2️⃣ Create Stack User and Assign Sudo Privileges

Best practice is to run DevStack as a non-root user with sudo privileges.

sudo adduser -s /bin/bash -d /opt/stack -m stack
sudo chmod +x /opt/stack
echo "stack ALL=(ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/stack

3️⃣ Clone the DevStack Repository
git clone https://git.openstack.org/openstack-dev/devstack
cd devstack

4️⃣ Create the DevStack Configuration File

Navigate to the devstack directory and create the local.conf file:

vim local.conf


Paste the following content:

[[local|localrc]]
ADMIN_PASSWORD=StrongAdminSecret
DATABASE_PASSWORD=$ADMIN_PASSWORD
RABBIT_PASSWORD=$ADMIN_PASSWORD
SERVICE_PASSWORD=$ADMIN_PASSWORD
HOST_IP=10.208.0.10


ℹ️ ADMIN_PASSWORD: The password you’ll use to log in to the OpenStack Dashboard (default username: admin).
HOST_IP: Your VM’s IP address (check using ip addr).

5️⃣ Install RabbitMQ and Run DevStack

Install RabbitMQ server and start the deployment:

sudo apt install rabbitmq-server -y
./stack.sh

🌱 Perfect for Beginners

This is an excellent hands-on project if you’re starting your journey with cloud computing, infrastructure, or DevOps.
Anyone with curiosity and patience can try this in their own homelab!

