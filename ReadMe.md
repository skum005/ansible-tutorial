# Ansible Tutorial

Ansible is a popular open-source IT automation tool. Its main job is to make your life easier by automating complex and repetitive tasks like setting up servers, deploying applications, and managing system configurations.

Think of it like having a master remote control for all your computers.

## What Ansible Does
Instead of you manually logging into one, ten, or even thousands of servers to perform a task (like installing a security update), you tell Ansible what you want the final state to be. Ansible then connects to all those servers and makes it happen automatically.

It's a key tool in Configuration Management and Infrastructure as Code (IaC). This means you write simple text files (called "Playbooks") to describe your infrastructure, and Ansible builds it for you

## Ansible Inventory:

An Ansible inventory file is a configuration file that defines the hosts (servers or devices) and groups of hosts that Ansible manages.
In other words, it tells Ansible "which machines to manage" and optionally "what variables or settings to use for each."

When you run an Ansible command or playbook, it needs to know:
- Which hosts to connect to
- How to connect (IP, SSH user, port, etc.)
- Any variables specific to those hosts or groups

That information lives in the inventory file.

By default, Ansible looks for the inventory file in: **/etc/ansible/hosts**

But you can specify a custom one with the -i option: 

```ansible-playbook -i inventory.ini site.yml```

### Inventory File Formats:

Ansible inventory can be created in different formats(ini & yaml). Example of inventory file in ini format is below  

``````
# inventory.ini

[webservers]
web1.example.com
web2.example.com ansible_host=192.168.1.10

[dbservers]
db1.example.com ansible_user=admin ansible_port=2222
``````

Here:
- **webservers** and **dbservers** are groups.
- You can assign host variables (like ansible_host, ansible_user).

Another example of inventory with various inventory parameters can be found [here](src/main/resources/inventory_files/inventory_example.ini) 

### Running commands against inventory file 

You can run commands using groups or hosts from the inventory: 

```ansible webservers -m ping```

This will connect to all hosts in the webservers group and run the ping module.

## Ansible Variables

Variables are used to store values. 
- Examples of variables that we had already seen in inventory files are ansible_host, ansible_connection, ansible_ssh_pass etc
- We can also define the variables inside the playbook. Below is example of a playbook(which adds a DNS entry) that uses a variable by simply adding a vars section.
- Variables can also be defined in a separate file called variables.yaml 
- Variables of the inventory files can be directly accessed in the playbooks using **Jinja 2 Templating** which is opening/closing double curly braces(e.g. '{{ ansible_host }})
- Another way of managing variables would be creating a file with a name of the host(e.g. web_server.yaml) and maintain the variables of that host in that file. All variables available in this file can be used in a playbook when it is run for that host. 
```
---
- name: Add DNS 
  hosts: localhost
  vars:
    dns_server: 10.1.250.10
  tasks:
    - lineinfile:
        path: /etc/resol.conf
        line: 'nameserver {{ dns_server }}'
```

### Variable types

- String variables - can hold a series of characters. They can be defined in inventory files, playbook or passed as commandline arguments. E.g. ```username: "admin"```
- Number variables - can hold integer or floating point values. They can be used in mathematical operations. E.g. ```max_connections: 100```
- Boolean variables - can hold either truthy or falsy values. They are often used in conditional statements. E.g. ```debug_mode: true``` 
- list variables - can hold ordered collection of values. Values can be of any type. Example below

```
packages:
    - nginx
    - postgressql
    - git
```

If you want to access a specific element in the list variable, we can use the index. E.g. ```{{ packages[0] }}```
Also there is a loop keywork which will enable us to loop through the list of values of the list variable. E.g. ```loop: {{ packages}}```

- Dictionary variables - can hold key value pair. Example below.

```
user: 
    name: admin
    password: secret
```

The Dictionary variables can be references using the following syntax ```{{ varname.key }} ```. E.g. ``` {{ user.name }} ```

### Variable Precedence: 

If a same variable is defined in multiple places(e.g. dns_server defined in a host level and at a graoup level in the inventory file), then
ansible uses the variable precedence to figure out which value to consider. 

THe comprehensive list of variable precedence can be seen in the below image

![Variable Precedence](src/images/ansible_variable_precedence.jpg)

### Register Directive - How to capture output of one task and pass it to another?

To capture output of one task and pass it to another - we can use register directive and specify the variable name whose output 
you want to capture. e.g. ```register: result```. Then specify the same variable in the var option of debug module. 

```
---
name: Test playbook

tasks:
    - shell: cat /etc/hosts
      register: result
    - debug: 
        var: result
```

Data stored depends on the what module was run & difference modules capture data in different formats. 
In the above example shell module was run, hence the command execution output was saved under this variable. 

If you want to print a specific value rather than printing the output, then we can call that key using the syntax result.key_name

Another easy way to see the output of a task(of a play) is by using -v option while executing the playbook. 

#### Scope of the register directive: 

Any variable created using register directive, falls under the scope of that host. That variable is associated to that host and is available for the rest of the playbook execution.

### Magic variables: 

Lets assume there are multiple hosts on which ansible is going to run a playbook but only for one of the hosts a variable is 
declared. But you would like the other hosts to access that variable.  This is where magic variables come into picture. There are 
different magic variables. Below are few examples and their usage. 

- **hostvars magic variable**: to get variables defined for a host from another host. Example usage where we can get the value of 
dns_server variable which is defined for web2.

```
tasks:
    - name: 'Install a package'
      debug: 
        msg: `{{ hostvars['web2'].dns_server }} `
```

Anything within the facts of a host can be retrieved using hostvars. Another accepted syntax for accessing hostvars is

```{{ hostvars['web2']['web2']}}```
```{{ hostvars['web2']['ansible_facts']['processor']}}```

- **groups magic variable**: Groups return all hosts defined under a group(in the inventory file). Example: ```{{ groups['group_name']}}```
- **group_names magic variable**: Returns all the groups that the current host is part of. Example: ```{{ group_names }}```
- **inventory_hostname variable**: Returns a name configured for a host in the inventory file 

### Ansible playbooks:

When you run a playbook and when ansible connects to a target machine, ansible collects information about the machine
such as its basic system info(architecture, processor, memory, serial number etc.), network connectivity, the different interfaces,
IP addresses, FQDN, mac_address, device information like disks, volumes, amount of space available etc. These collected information
is known as ansible facts. 

Ansible gathers all this information using the setup module which implicitly runs when executing the playbook(even if you didn't use it in your playbook).

All facts gathered are stored in a variable called **ansible_facts**. Example to print ansible_facts

```
- tasks:
    name: 'Print ansible facts'
    debug:
        var: ansible_facts
```

To access a specific ansible facts use the syntax ``````

To disable gathering facts, add an option called **gather_facts** and assign a value of **no**. Also it can be set in the **ansible.cfg** file. 
Setting in the playbook takes precedence if gather_facts is defined in both **ansible.cfg** and a playbook. 

Ansible gathers facts of the hosts that are only part of the playbook but not all the hosts mentioned in the inventory file. 

## Ansible Playbooks

### What is ansible playbook?

An Ansible Playbook is a YAML file that contains a set of instructions used to automate IT tasks. 
While a "play" is a single mapping between a group of hosts and their tasks, a playbook is the overall document that can contain one or many plays.

If a play is a "chapter," the playbook is the "book" that tells the complete story of how your infrastructure should be configured.

### Key Characteristics

Declarative: You describe the desired state (e.g., "Nginx should be installed") rather than the manual steps to get there.

Idempotent: You can run a playbook multiple times safely. If the system is already in the correct state, Ansible won't change anything.

Human-Readable: Written in YAML, making it easy for both developers and operations teams to read without needing to be a programmer.

### Anatomy of a Playbook

A typical playbook consists of several sections:

Plays: The top-level structure that connects hosts to tasks. Defines set of activities(tasks) to be run on hosts

Hosts: The specific servers (defined in your inventory) where the automation will run.

Tasks: The actual steps to be executed (e.g., installing a package, copying a file) on the declared hosts.

Modules: The "tools" used by tasks to perform work (like apt, yum, copy, or service).

Variables: Values that can change based on the environment (e.g., db_port: 5432).

Handlers: Special tasks that only run when "notified" by another task (e.g., restarting a service only if its config file changed).

### Verifying playbooks

Verifying a playbook before running it is a crucial step to ensure the intended changes work fine and allows us to catch & rectify
any errors beforehand. 
Ansible offers below options to verify the playbooks. 

- **syntax check**: To perform quick syntax check we use this option. Command: ```ansible-playbook --syntax-check <play_book_name>```
- **check mode**: Is a dry run mode where no actual changes are made on the hosts. It allows us to see 
what changes the playbook will make without applying them. To run a playbook in check mode, use a --check option. 
Example command: ```ansible-playbook <name_of_the_playbook> --check```

Not all ansible modules support check mode. If a module doesn't support checkmode then it would be skipped when the playbook is executed 
in check mode. 
- **diff mode**: Shows the difference between the current state and the state after the playbook is run. It provides a before 
and after comparison which will be useful to understand what changes the playbook will make. To run a playbook in diff mode 
use a --diff option. Example command: ```ansible-playbook <name_of_the_playbook> --diff```

Both check and diff mode can be used in combination. Example ```ansible-playbook <name_of_the_playbook> --check --diff```

- lint: Ansible lint is a command-line tool that perform linting on playbooks, roles and collections. It checks the code for potential
errors, bugs, stylistic errors and suspicious constructs. Command: ```ansible-lint <name_of_the_playbook>```. Below are the examples 
of few errors that ansible-lint catches 
  - Incorrect indentation
  - deprecated modules
  - missing attributes

### Sample playbook

```
-
name: Print message and date
hosts: all
tasks: 
    - name: 'Print a message'
      command: 'echo hello-world'
    
    - name: 'Print date'
      command: date
```

### Conditionals and Loops in Playbook

#### Conditionals: Use the **when** keyword for specifying a condition. 

Example of a playbook with conditional statement is below, which installs nginx package only when the os is "RedHat"

```
---
- name: Install a package
  hosts: all
  tasks:
    - name: Install package
      yum:
        name: nginix
        state: present
      when: ansible_os_family == "RedHat"
```

We can combine conditions using **and/or** operators based on the requirement. 

Example for **or** Operator: ```when: ansible_os_family == "RedHat" or ansible_os_family == "SUSE"```
Example for **and** Operator: ```when: ansible_os_family == "RedHat" and ansible_distribution_version == "16.04"```

#### Loops: 

We can use **loop** and **with_items** keywords to lop through list of items. Example below

```
---
- name: Install list of packages
  hosts: all
  vars:
    packages:
      - nginx
      - mysql
      - apache
  tasks:
    - name: Install '{{ item }} package
      yum:
        name: '{{ item }}'
        state: present
      loop: '{{ packages }}'
```

Example of loop and condition is below. 

```
---
- name: Install list of packages
  hosts: all
  vars:
    packages:
      - nginx
      - mysql
      - apache
  tasks:
    - name: Install '{{ item }} package
      yum:
        name: '{{ item }}'
        state: present
      when: ansible_os_family == "RedHat"
      loop: '{{ packages }}'
```

Conditionals based on ansible_facts

## Ansible Modules

Think of Ansible modules as the "tools in the belt" of the Ansible engine. While Ansible provides the framework and the connection to your servers, the modules are the bits of code that actually do the heavy lifting.

### What is Ansible Module:

A module is a standalone script that Ansible pushes to a managed node (the target server) to execute a specific task. Once the task is finished, the module is removed.

Each module is designed to be idempotent, which is a fancy way of saying: "If the server is already in the desired state, the module won't change anything."

### Commonly used modules

Below are the list of modules and its common use case

| Category   | Module                     | Description                               | Common Use Case                                           |
|------------|-----------------------------|-------------------------------------------|------------------------------------------------------------|
| System     | ansible.builtin.user        | Manages user accounts and groups.         | Creating a deploy user with a specific UID.               |
|            | ansible.builtin.service     | Controls services (start, stop, restart). | Ensuring nginx is started and enabled on boot.            |
|            | ansible.builtin.hostname    | Manages the system hostname.              | Setting a unique name for a new cloud instance.           |
| Files      | ansible.builtin.copy        | Copies files from local to remote.        | Pushing a static index.html to a web server.              |
|            | ansible.builtin.template    | Templates a file using Jinja2.            | Creating a dynamic config file with variables.            |
|            | ansible.builtin.file        | Manages file/directory attributes.        | Creating a log directory with 0755 permissions.           |
|            | ansible.builtin.lineinfile  | Ensures a specific line is in a file.     | Adding a line to /etc/hosts or sudoers.                   |
| Packages   | ansible.builtin.package     | Generic OS package manager.               | Installing git regardless of the OS (Apt/Yum).           |
|            | ansible.builtin.pip         | Manages Python library dependencies.      | Installing django or flask in a virtualenv.               |
| Commands   | ansible.builtin.command     | Executes a command on the target.         | Running a simple script that has no specific module.      |
|            | ansible.builtin.shell       | Executes commands through a shell.        | Using pipes `|` or redirects `>` in a command.            |
| Cloud/Net  | amazon.aws.ec2_instance     | Create/manage AWS EC2 instances.          | Spinning up a new web server in a specific VPC.           |
|            | ansible.builtin.uri         | Interacts with HTTP/HTTPS APIs.           | Sending a POST request to trigger a Webhook.              |
| Utility    | ansible.builtin.debug       | Prints statements during execution.       | Checking the value of a variable during a run.            |
|            | ansible.builtin.git         | Deploys software from git checkouts.      | Cloning a repository to a specific directory.             |


Here are **clean, ready‑to‑paste sample Ansible task snippets** for *every module* in your table. Each example is minimal, realistic, and follows common best practices.

---

## 🖥️ System Modules

### `ansible.builtin.user`
```yaml
- name: Create deploy user with specific UID
  ansible.builtin.user:
    name: deploy
    uid: 1050
    shell: /bin/bash
    state: present
```

### `ansible.builtin.service`
```yaml
- name: Ensure nginx is started and enabled
  ansible.builtin.service:
    name: nginx
    state: started
    enabled: true
```

### `ansible.builtin.hostname`
```yaml
- name: Set system hostname
  ansible.builtin.hostname:
    name: webserver-01
```

---

## 📁 File Management Modules

### `ansible.builtin.copy`
```yaml
- name: Copy static index.html to web server
  ansible.builtin.copy:
    src: files/index.html
    dest: /var/www/html/index.html
    mode: '0644'
```

### `ansible.builtin.template`
```yaml
- name: Deploy templated config file
  ansible.builtin.template:
    src: templates/app.conf.j2
    dest: /etc/myapp/app.conf
    mode: '0644'
```

### `ansible.builtin.file`
```yaml
- name: Create log directory with permissions
  ansible.builtin.file:
    path: /var/log/myapp
    state: directory
    mode: '0755'
```

### `ansible.builtin.lineinfile`
```yaml
- name: Add entry to /etc/hosts
  ansible.builtin.lineinfile:
    path: /etc/hosts
    line: "10.0.0.5   internal-api"
```

---

## 📦 Package Management Modules

### `ansible.builtin.package`
```yaml
- name: Install git on any OS
  ansible.builtin.package:
    name: git
    state: present
```

### `ansible.builtin.pip`
```yaml
- name: Install Django in virtualenv
  ansible.builtin.pip:
    name: django
    virtualenv: /opt/venvs/myapp
```

---

## 🧾 Command Execution Modules

### `ansible.builtin.command`
```yaml
- name: Run a simple script
  ansible.builtin.command: /usr/local/bin/myscript.sh
```

### `ansible.builtin.shell`
```yaml
- name: Run command with pipe
  ansible.builtin.shell: "cat /var/log/syslog | grep ERROR"
```

---

## ☁️ Cloud & Networking Modules

### `amazon.aws.ec2_instance`
```yaml
- name: Launch EC2 instance
  amazon.aws.ec2_instance:
    name: webserver
    instance_type: t3.micro
    image_id: ami-0abcd1234ef567890
    vpc_subnet_id: subnet-12345678
    security_group: sg-12345678
    wait: true
```

### `ansible.builtin.uri`
```yaml
- name: Trigger webhook via POST
  ansible.builtin.uri:
    url: https://api.example.com/webhook
    method: POST
    body: '{"event": "deploy"}'
    body_format: json
    status_code: 200
```

---

## 🛠️ Utility Modules

### `ansible.builtin.debug`
```yaml
- name: Print variable value
  ansible.builtin.debug:
    msg: "The environment is {{ env }}"
```

### `ansible.builtin.git`
```yaml
- name: Clone repository
  ansible.builtin.git:
    repo: https://github.com/example/app.git
    dest: /opt/app
    version: main
```

---