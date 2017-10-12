# Introduction
This is only a draft. It contains only a high-level plan of the guide.
I'll rewrite it after initial approve.

You can take a look at my previous article, "[Configure and use salt-ssh](https://www.linode.com/docs/applications/configuration-management/configure-and-use-salt-ssh)", demonstrating my expertise.


# Before you begin
- You'll have to have a management server, which will be used to create and manage your linode servers.
  It it totally possible that management server is also hosted on Linode, but you can use any other server or even your laptop. The only condition is that it' capable of installing and executing salt-cloud.
- Generate an API Key

# Installation
- Install salt, salt-cloud via bootstrap script.
    Download Salt bootstrap script:

    `# wget -O bootstrap-salt.sh https://bootstrap.saltstack.com`

    Install Salt, Salt Master and Salt Cloud.

    `# sudo sh bootstrap-salt.sh -L`

## Configuration
- Set up provider configuration

Edit `/etc/salt/cloud.providers.d/linode.conf`

- Set up profile configuration

Edit `/etc/salt/cloud.profiles.d/linode-london-1024.conf`

- Test access to Linode's API

` # salt-cloud --list-locations li`

- List available locations,images and sizes.

## Using salt-cloud
- Create Linode server
- Destroy Linode server
- Get information about running servers
- Configuring bootstrap script when deploying VM

## Using cloud map files to manage complex environments
- Configure cloud map 
- Create Multiple Linodes using cloud map 
