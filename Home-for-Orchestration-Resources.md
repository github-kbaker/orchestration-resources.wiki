Welcome to the orchestration-resources wiki!

heat_template_version: 2018-03-19

description: HOT template for two interconnected VMs with floating ips.

parameters:
  image_id:
		type: string
		description: Image Name

  secgroup_id:
		type: string
		description : Id of the security groupe

  public_net:
		type: string
		description: public network id

resources:
  private_net:
		type: OS::Neutron::Net
		properties:
		  name: private-net

  private_subnet:
		type: OS::Neutron::Subnet
		properties:
		  network_id: { get_resource: private_net }
