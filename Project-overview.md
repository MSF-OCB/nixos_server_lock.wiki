# Aim

The aim of this project is to provide the possibility to quickly, easily, and autonomously secure the data partition of a server in case of emergencies.
To reach this goal, we developed a small web application which will be included in our standard server configuration and which will allow
the management of a field project, to simply click on a button to deactivate the decryption key of all servers in their network for which this functionality has been enabled.
Whenever required, a backup key can be used to re-enable the decryption key and resume normal operations.

The main requirements were the following:
1. The application should be as simple as possible, given that it will be mainly used during high-stress emergency situations
1. The operation of securing the servers should be quick. We cannot afford needing to wipe the whole hard drive
1. The application should be accessible from anywhere within the local network, without authentication, we prefer an (accidental) denial of service attach over the potential loss of data
1. The application should not rely on any internet connectivity

# Architecture
