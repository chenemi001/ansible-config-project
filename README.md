
# 🛠️ Configuration Management using Ansible

This project demonstrates how to use **Ansible** — an open-source configuration management and automation tool — to automatically install packages and configure servers.  
It was developed as part of a DevOps learning project to explore how **Infrastructure as Code (IaC)** enables consistent, repeatable, and scalable system configuration.

---

## 🚀 Project Overview

The goal of this project is to show how **Ansible** can be used to automate server setup without manual configuration.  
Using Ansible, I created:
- An **inventory file** that defines target hosts (in this case, `localhost`).
- A **playbook** that installs and configures software automatically.
- A **configuration file (ansible.cfg)** for smoother execution.

This project runs completely on **Ubuntu (via WSL)** and is developed inside **Visual Studio Code**.

---

## 📂 Project Structure

ansible-config-project/
│
├── inventory           # Defines the target servers (localhost)
├── playbook.yml        # Contains the automation instructions
├── ansible.cfg         # (Optional) Configuration for Ansible behavior
└── README.md           # Project documentation

---

## ⚙️ Technologies Used

- **Ansible (Core 2.16.3)**
- **Ubuntu on Windows Subsystem for Linux (WSL)**
- **Visual Studio Code**
- **Git & GitHub**

---

## 🧾 Setup and Configuration Steps

1. **Install Ansible on Ubuntu (WSL):**
   ```bash
   sudo apt update
   sudo apt install ansible -y
   ansible --version

2. **Create your project directory:**

   mkdir ~/ansible-config-project
   cd ~/ansible-config-project
   
3. **Create the inventory file (`inventory`):**

   [webservers]
   localhost ansible_connection=local
   
4. **Create the playbook file (`playbook.yml`):**

   
   ---
   - name: Install and configure nginx
     hosts: webservers
     become: yes

     tasks:
       - name: Install nginx
         ansible.builtin.apt:
           name: nginx
           state: present
           update_cache: yes

       - name: Ensure nginx is running
         ansible.builtin.service:
           name: nginx
           state: started
  

5. **Run the playbook:**


   ansible-playbook -i inventory playbook.yml
---

## 🧠 What This Project Demonstrates

* How to **automate software installation** with Ansible.
* How to **define and manage configuration** using YAML playbooks.
* How to **use inventory files** to target specific servers.
* How to **run Ansible locally** on a development environment.
* The concept of **Idempotency** — ensuring repeated runs don’t cause unnecessary changes.

---

## ✅ Expected Output

When you run the playbook successfully, you’ll see output similar to:

PLAY [Install and configure nginx] *******************

TASK [Install nginx] *********************************
changed: [localhost]

TASK [Ensure nginx is running] ***********************
ok: [localhost]

PLAY RECAP *******************************************
localhost : ok=2  changed=1  unreachable=0  failed=0

---

## 🏁 Project Outcome

By automating these configurations with Ansible:

* Server setup became **consistent and repeatable**.
* Manual errors were **eliminated**.
* Deployment time was **reduced**.
* The process demonstrated **DevOps best practices** for configuration management.

---

## 👩🏽‍💻 Author

**Victoria Ojochenmi Audu**
Frontend Developer | DevOps Enthusiast | NNPC Intern
📧 [Email](mailto:victoriaaudu@example.com) | 🌐 [GitHub](https://github.com/victoriaaudu)

---

## 📜 License

This project is open-source and available under the [MIT License](LICENSE).

---

