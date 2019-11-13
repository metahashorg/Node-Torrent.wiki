Please pay attention that this package can **ONLY** be installed on devices running **UBUNTU 18**.

In order to run Infrastructure torrent node you have to do the following:
1. `apt install libgoogle-perftools4 libgmp10 liburiparser1` (this libraries are required for installing this particular deb package)
2. `wget LINK` (Please, put in here the link to the latest metahash-torrent.deb)
3. `dpkg -i NAME OF THE FILE` (NAME OF THE FILE - the deb package’s current name , for v 1.0: `mh-torrent_1.0.deb`)
4. `cd /opt/mh-torrent`
5. `wget https://raw.githubusercontent.com/metahashorg/Node-Torrent/blob/ubuntu18/pre_compiled/config.conf`
6. `./torrent.sh ./config.conf`
