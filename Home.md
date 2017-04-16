# Deploying steps
Create director going through steps described in a documentation

https://access.redhat.com/documentation/en-us/red_hat_openstack_platform/10/html/director_installation_and_usage/chap-installing_the_undercloud

Follow the procedure till point 5.6
then use templates use provided in the repo

Download templates
* cd ~/templates
* git clone https://github.com/PrzemekGrygiel/RHOS10_OVS_with_DVR.git
* cd RHOS10_OVS_with_DVR/

### OVS with DPDK 
* cd ovs-dvr-dpdk/
### OVS without DPDK
* cd ovs-dvr-km/

# After environment deployment create DPDK VM as described here:
https://access.redhat.com/documentation/en-us/red_hat_openstack_platform/10/html-single/network_functions_virtualization_configuration_guide/#sect-ovd-dpdk-flavor-deploy-instance