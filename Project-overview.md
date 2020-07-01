# Aim

The aim of this project is to provide field staff with the possibility to **quickly, easily, and autonomously secure the data partition of a server in case of emergencies**.
To reach this goal, we developed a small web application which will be included in our standard server configuration and which will allow
the management of a field project, to simply click on a button to deactivate the decryption key of all servers in their network for which this functionality has been enabled.
Whenever required, a **backup key** can be used to re-enable the decryption key and resume normal operations, this backup key is kept by the HQ IT team.

# Requirements

The main requirements were the following:
1. The application should be as easy-to-use as possible, given that it will be mainly used during high-stress emergency situations.
1. The operation of securing the servers should be quick (matter of seconds). We cannot afford needing to wipe the whole hard drive.
1. The application should be accessible from anywhere within the local network, without authentication, we prefer an (accidental) denial of service attack over the potential loss of data.
1. The application should not rely on any internet connectivity.

# Architecture
The data partition of all our servers, the part of the hard disk which contains all of the actual sensitive data, is encrypted with an [industry-standard encryption scheme][dmcrypt]. The encrypted partition can be unlocked with either of two keys:
1. the primary key used during normal operations which the server can obtain while booting; and
1. a backup key which is created during the server installation and securely kept by the HQ IT unit in order to be able to recover the data and restore functionality if the primary key would somehow be lost (or deliberately disabled).

A safe, and very fast method to render this data partition inaccessible, therefore consist in securely deactivating the primary key so that it no longer unlocks the data partition. The server will remain fully functional and remotely manageable, but the application data stored on it will not be accessible and any applications needing this data, will not be started any more.

To summarise, we rely on the encryption of the data partition to protect our data in the absence of a key to unlock the data partition, which is exactly what encryption is designed to do.

When needed, we can use the backup key kept at HQ to re-activate the disabled primary key, restoring all functionality as before.

[dmcrypt]: https://en.wikipedia.org/wiki/Dm-crypt

