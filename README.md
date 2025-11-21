# IONIC Infrastructure

This repository contains the complete collection of Ansible playbooks and roles for the IONIC Cybersecurity Competition infrastructure.

### Deployment Examples

Running the development playbook:
```shell
$ ansible-playbook playbooks/ctfd.yml \
	--ask-become-pass \
	--ask-vault-pass \
	-e "ansible_user=ionic" \
	-e "env=dev" \
	-i hosts.dev
```

Running the production playbook:
```shell
$ ansible-playbook playbooks/ctfd.yml \
	--ask-become-pass \
	--ask-vault-pass \
	-e "ansible_user=ionic" \
	-e "env=prod" \
	-i hosts.prod
```
