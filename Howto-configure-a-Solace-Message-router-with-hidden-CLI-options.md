# Table of contents
* [Configuration possibilities](#configuration-possibilities)
   * [GUI-Tools](#gui-tools)
   * [Legacy SEMP](#legacy-semp)
   * [SEMPv2](#sempv2)
   * [Cli](#cli)
* [Approach complete configuration](#approach-for-a-complete-configuration)
   * [Usage Cli](#usage-cli)
   * [Hidden options](#hidden-options)
* [Requirements for starting cliscripts](#requirements-for-starting-cliscripts)
   * [Add user](#add-user)
   * [Add public key](#add-public-key)
   * [Adjust docker image](#adjust-docker-image)
   * [Publish SSH Port](#publish-ssh-port)
* [The right tool](#the-right-tool)
   * [Requirements Solace](#requirements-solace)
   * [Requirements Ansible](#requirements-ansible)
   * [Ansible samples](#ansible-samples)
* [Application of the Approach](#application-of-the-approach)
* [About the Author](#about-the-author)



# Configuration possibilities
After installation of a Solace message broker various configuration tasks are required to integrate your message router in 

your environment and provide a stable, reliable and secure operation.
There are various tools around for configuration. The focus will be on automation possibilities of the various tools and 

approaches. It is assumed that there is no access to the docker host.
This instruction has its focus on a docker installation but it should also work for Solace appliances.
## GUI-Tools
The following GUI tools exist:
* Soladmin
* WebGUI
These tools are not useable for an automatic configuration. The current WebGUI offers only a subset of existing 

configuration possibilities. Soladmin has many more configuration possibilities but it is using the SEMP legacy API.
## Legacy SEMP
The Legcay SEMP API will vanish sooner or later. It offers a wider range for configuration than the new SEMPv2 API but you 

have to know all the XML tags. You can get these infos either by examining the xsd-File or by using the debug mode in the 

soladmin GUI-Tool. Here is a simple example for using the SEMP-API
```SEMP-Example
#!/bin/bash
URL=https://myserver.mydomain.com:8943/SEMP
CRED=admin:admin
CACERT=/tmp/certs/CAcert.pem
VPNNAME="$1"
CREATE_VPN="\
<rpc  semp-version=\"soltr/8_13_1VMR\">
    <create>
        <message-vpn>
            <vpn-name>${VPNNAME}</vpn-name>
        </message-vpn>
    </create>
</rpc>\
"
START_VPN="\
<rpc  semp-version=\"soltr/8_13_1VMR\">
    <message-vpn>
        <vpn-name>${VPNNAME}</vpn-name>
        <no>
            <shutdown></shutdown>
        </no>
    </message-vpn>
</rpc>\
"
echo "${CREATE_VPN}" | curl --cacert ${CACERT} -d @- -u "${CRED}" "${URL}"
echo "${START_VPN}" | curl --cacert ${CACERT}  -d @- -u "${CRED}"  "${URL}"
```

## SEMPv2
The SEMPv2/REST API will be future interface for configuring a Solace message router. Currently it is not complete. For 

this reason you can't use it for a complete message router configuration. You find some ansible playbooks using the REST 

API and the ansible URI module on github:

* [Solace-CI-CD-demo](https://github.com/srajgopalan/solace-ci-cd-demo)
 
## CLI
The CLI is currently the only tool that allows a complete configuration of a Solace message router. If you connect to a 

Solace message router via SSH port 2222 with the default admin user the Cli will be the login program of this user.
```SSH Connect
[utehrani@uvairz0106 ~]$ ssh -p 2222 admin@uvairz0106sv
Solace PubSub+ Standard
Password:
Solace PubSub+ Standard Version 9.0.0.17

The Solace PubSub+ Standard is proprietary software of
Solace Corporation. By accessing the Solace PubSub+ Standard
you are agreeing to the license terms and conditions located at
http://www.solace.com/license-software

Copyright 2004-2018 Solace Corporation. All rights reserved.

To purchase product support, please contact Solace at:
https://solace.com/contact-us/

Operating Mode: Message Routing Node

solace1>
```
On the prompt you can start configuring your message router either by using single commands or by running Solace scripts 

which have to reside under /usr/sw/jail/cliscripts.

## Transfer files
For a complete configuration of a message router various files has to be transferred to the running solace container, e.g.:
* Certificates
* scripts

If we run a Solace container we normally have no access to the docker host. So passing files via a volume on the host is 

not a possible option.
According to Solace docs you have to create a filetransfer user. Only SFTP is working. For pushing a file via SFTP you have 

to use a here string like in the following example.

```SFTP put
[root@myserver utehrani]# sftp  -P  2222 filetransfer@solace:/cliscripts  <<< $'put create_vpn.sh'
Warning: Permanently added the ECDSA host key for IP address '[1.1.1.1]:2222' to the list of known hosts.
Solace PubSub+ Standard
Password:
Connected to solace.
Changing to: /cliscripts
sftp> put create_vpn.sh
Uploading create_vpn.sh to /cliscripts/create_vpn.sh
create_vpn.sh                                                                                               100%  703     

0.7KB/s   00:00
```
# Approach for a complete configuration
As discussed in the preceding chapters the Solace cli seems to be the only tool for providing a complete configuration.
To use it in an automated way we have to be able to start the cli and pass a certain  script as a command option.   
## Usage cli
If you check all Solace related docs there is no official document around describing the capabilities of the Solace cli 

regarding command-option. If try to get a usage for the cli command you will have no access

```Cli usage
[root@solace1 ~]# /usr/sw/loads/currentload/bin/cli -h
/usr/sw/loads/currentload/bin/cli: invalid option -- 'h'
[root@solace1 ~]# /usr/sw/loads/currentload/bin/cli -?
/usr/sw/loads/currentload/bin/cli: invalid option -- '?'
[root@solace1 ~]# /usr/sw/loads/currentload/bin/cli --help
/usr/sw/loads/currentload/bin/cli: unrecognized option '--help'
```
Nevertheless the cli seems to support some options because you get the answer **_unrecognized option_** to stdout.

## Hidden options
Because there is no documentation around and the cli offers no usage we check the binary file with the **_strings_** 

command. We were able to determine the following supported options:

```cli options
[OPTION]...
   where:
   OPTION is one of the following:
     -D daemon mode.  Process is detached from stdin/out/err
     -l LEVEL: set initial logging level to LEVEL
          where LEVEL: DEBUG (DEFAULT), INFO, WARN, ERROR, FATAL or OFF
     -m MASK: set initial eventId mask to MASK
     --internal-log-buffer-size SIZE: set the buffer size used for
           internal logs to SIZE
     -d DIRNAME: set initial unique directory name. If not specified
          user's home directory is used
     -g force creation of IPC resources
     -v display version information
     --soldebug-init-rc <filename>: name a file containing soldebug
           commands that will be executed early in the startup sequence
           (before threads are spawned). If not specified this value
           defaults to loads/currentload/soldebugInitRc
     --no-node-identifying-mac-addr: do not initialize the node
           identifying macaddress
     --ipc-arenas-to-use-override <mask>: mask indicating which IPC
           message arenas the process should attach to. Overrides
           any hard-coded arenas
     -s INIT_SCRIPT : execute CLI script and exit
        where INIT_SCRIPT specifies the complete path and filename
     -e auto exit mode. Typically used with -s to execute a script
           then exit. e.g  '-es cli.init'
     -a standalone mode - start up even if core processes are
          unavailable
     -p disable prompts - suppresses user prompts (always answer 'y')
     -A force authorization to allow starting from the cmd line
     -u set inactivity timeout in seconds (-1 = disable)
     -c <string>: options passed through SSH login:
                  <kill> terminates an existing active CLI session
     --no-create-prefix : Disable "create" prefix
```
By using the following options we are now able to configure the message broker without any interactivity:
* -e (Auto exit mode)
* -p (disable prompts)
* -A ( force authorization)
* -s (Passing a script and exit)

# Requirements for starting cliscripts 
For our purpose to start cliscripts via SSH the following requirements has to be fulfilled:
* Add an additional user
* Login by public key authentication
* Appropriate rights assigned to this user

## Add User
We will create a new user ansible belonging to the predefined group sysadmin. According to the /etc/sudoers file of Solace 

message routers all members of the sysadmin group has the right to run any command without password.

```sudoers
[root@solace1 ~]# grep sysadmin /etc/sudoers
%sysadmin ALL=(ALL)             NOPASSWD: ALL
```
We add the user with the following command:
```useradd
luseradd -g sysadmin ansible
```
## Add Public key
Furthermore we add the public key for the user we want to use on the configmanagement server to the authorized key file of 

the newly created user ansible on the message router.
## Adjust docker image
On Solace appliances we have to do the last steps manually. For solace message routers based on a docker image 
we can build an adjusted solace image by creating a dockerfile with the following content:
```Dockerfile
FROM solace/solace-pubsub-standard:9.0.0.17
MAINTAINER Ulrich Tehrani "ulrich.tehrani@t-systems.com"
ARG authorized_keys
RUN luseradd -g sysadmin ansible
USER ansible
WORKDIR /home/ansible
RUN mkdir .ssh && \
    chmod 0700 .ssh
RUN echo "$authorized_keys"  >> .ssh/authorized_keys && \
    chmod 600 .ssh/authorized_keys
```
We create the new image by using the following command. We just pass the name of the Dockerfile, the tag of the image and 

the authorized_keys as a build argument.
```docker build
docker build -f Dockerfile --build-arg authorized_keys=$(cat ~utehrani/.ssh/id_rsa.pub)  -t solace/solace-pubsub-standard-

ansible:9.0.0.17 .
```
## Publish SSH Port
To reach the solcae container via port 2222 it is necessary to publish this port to an appropriate port and interface on 

the docker host.
# The right tool
In the preceding chapters we talked about general approaches for a complete configuration of a solace message router. We 

found out that the solace cli is the only way to do a complete message router configuration. Furthermore we found out that 

it is possible to start cliscripts by ssh authentication using hidden options of the cli. Furthermore we showed that solace 

SFTP-server capabilities allows us to put files to a running container. Now we will check which configuration management 

tool fits best to Solace capabilities and constraints.
## Requirements Solace
Nearly all configuration management tools are working with an agent that has to be installed on the managed node. I assume 

that it is forbidden to install an additional software on a solace message router. For this reason an agentless tool will 

be prefered. Ansible is famous because of this feature. On the other hand Ansible has some other requirements regarding the 

managed node. We will discuss these requirements in the next chapter

## Requirements Ansible
By default, Ansible uses the python interpreter located at _/usr/bin/python_ to run its modules. If you check latest 

version of Solace message broker you find Python 2.7.5 installed. 

## Ansible samples
Please check the code part on GitHub.

# Application of the approach
The approach described here is completely independent of the deployment environment for the Solace message brokers, whether 

they are in the Cloud (own deployment or a managed service), on premise in Docker running in a virtual machine, on 

Openshift, Pivotal, etc. , or a Solace appliance. Typically, a larger scale deployment includes many different 

environments, what Solace refers to as a Hybrid Event Mesh.

**_should we include a diagram that shows how a central config management tool can be used to manage a hybrid event mesh? 

would that make it clearer?_**


# About the Author
**_Ulrich Tehrani_** works for **_T-Systems Schweiz AG_** as Senior System Engineer in the Portfolio Unit **_Digital 

Solutions_** and is based in Basel, Switzerland.
His passion are the **_Internet of Things (IoT), Big Data, Linux and IAM solutions._**
Ulrich can be reached at ulrich.tehrani@t-systems.com.

T-Systems uses Solace for some of the most challenging IoT deployments such as global connected car projects with millions 

of cars, as well as the default message broker for small scale IoT projects with only 10s to 100s of connected devices. 

