<a id="netbox-dynamic-inventory-integration-with-semaphore"></a>

![Ansible Badge](https://img.shields.io/badge/ansible-%23000.svg?style=for-the-badge&logo=ansible&logoColor=white)
![Netbox Badge](https://img.shields.io/badge/Netbox-%23F00.svg?style=for-the-badge&logo=netbox&logoColor=white)
<!-- ![Semaphore Badge](https://img.shields.io/badge/Semaphore-%23187EBB.svg?style=for-the-badge&logo=semaphore&logoColor=white) -->

<a id="-key-features"></a>

## 🛠 Key Features

This repository demonstrates the use of the `netbox.netbox.nb_inventory` plugin to create a dynamic inventory in Semaphore. It enables automatic synchronization of data from Netbox, simplifying the management of your infrastructure and the execution of Ansible playbooks.

<a id="-setup"></a>

## 🔧 Setup

<a id="requirements"></a>

### Requirements

- Access to Semaphore
- Access to Netbox with configured API

<a id="-netbox-setup"></a>

### 🔑 Netbox Setup

Ensure your Netbox is configured and accessible for API interaction. Obtain an API token which will be used to authenticate requests.

<a id="-configuration-in-semaphore"></a>

### 📡 Configuration in Semaphore

1. In Semaphore, go to the inventory section.
2. Create a new inventory.
3. Enter the following settings for the plugin configuration:

   ```yaml
   plugin: netbox.netbox.nb_inventory
   api_endpoint: https://netbox.example.com
   token: "{{ lookup('ansible.builtin.env', 'NETBOX_TOKEN') }}"
   validate_certs: true
   config_context: False
   ```

   Replace the endpoint with your NetBox URL. Do not commit an API token in the
   inventory configuration. Store `NETBOX_TOKEN` as a Semaphore environment secret
   and attach that environment to the task template. Use an HTTPS endpoint and keep
   certificate validation enabled; install the NetBox CA on the runner when using a
   private CA.

<a id="-usage"></a>

## 🚀 Usage

Once configured, you can run Ansible playbooks in Semaphore using the dynamic inventory which automatically updates host data from your Netbox.

<a id="-further-documentation"></a>

## 📚 Further Documentation

Learn more about the `netbox.netbox.nb_inventory` plugin and its capabilities in the [official Ansible documentation](https://docs.ansible.com/ansible/latest/collections/netbox/netbox/nb_inventory_inventory.html).
