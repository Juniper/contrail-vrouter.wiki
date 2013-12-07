## Instructions for XenServer 6.1

In a XenServer DDK VM checkout the OpenContrail source code.
KERNEL_SOURCE is a directory where the linux kernel (with XenServer patches) is present.

1. Compile OpenContrail vrouter kernel module and agent:
```
    scons --target=i686 --kernel-dir=${KERNEL_SOURCE} src/vnsw/agent:vnswad
    scons --target=i686 --kernel-dir=${KERNEL_SOURCE} src/vnsw/dp
    scons src/sandesh/common
    scons src/sandesh/library/python
```
2. Build the OpenContrail thrift service
```
scons build/bin/thrift
build/bin/thrift -o build/debug/vnsw/agent/openstack -gen py src/vnsw/agent/openstack/instance_service.thrift
```

## On the target machine:
1. Install vnswad and the binaries in build/debug/vnsw/dp/utils in /opt/contrail/bin
2. Copy the kernel module to /lib/modules/<version>/extra/net/vrouter/vrouter.ko
3. Install python thrift client library: https://pypi.python.org/packages/source/t/thrift/thrift-0.8.0.tar.gz
4. Install python uuid library: https://pypi.python.org/packages/source/u/uuid/uuid-1.30.tar.gz
5. Install the python instance service library (build/debug/vnsw/agent/openstack/gen-py)
6. Install the sandesh python library (build/debug/tools/sandesh/library/python/dist/sandesh-0.1dev.tar.gz)
7. Create the agent configuration file (/etc/contrail/agent.conf)
```
<?xml version="1.0" encoding="utf-8"?>
<config>
    <agent>
        <!-- Physical ports connecting to IP Fabric -->
        <vhost>
            <name>xenbr1</name>
            <ip-address>10.x.x.x/24</ip-address>
            <gateway>10.x.x.x</gateway>
        </vhost>
        <eth-port>
            <name>eth1</name>
        </eth-port>
        <xmpp-server>
	    <ip-address>10.x.x.x</ip-address>
	</xmpp-server>
    </agent>
</config>
```
