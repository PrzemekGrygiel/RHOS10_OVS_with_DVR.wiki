# Deploying steps
Create director going through steps described in documentation
https://access.redhat.com/documentation/en-us/red_hat_openstack_platform/10/html/director_installation_and_usage/chap-installing_the_undercloud
Follow the procedure till point 5.6
https://access.redhat.com/documentation/en-us/red_hat_openstack_platform/10/html/director_installation_and_usage/chap-configuring_basic_overcloud_requirements_with_the_cli_tools#sect-Creating_the_Overcloud_CLI
Download templates from git
git clone https://github.com/PrzemekGrygiel/RHOS10_OVS_with_DVR.git


# After environment deployment create DPDK VM as described here:
https://access.redhat.com/documentation/en-us/red_hat_openstack_platform/10/html-single/network_functions_virtualization_configuration_guide/#sect-ovd-dpdk-flavor-deploy-instance