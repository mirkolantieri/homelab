# Homelab Ansible

Homelab is a home server management project, automated in `Ansible` for dealing with a nice spin of a Fedora Linux server, approached with a DevOps mentality.

## Installation

To make use of this project, ensure to have `python` installed and use the package manager [pip](https://pip.pypa.io/en/stable/) to install ansible.

```bash
python3 -m pip install --user ansible
```

## Usage

To run a playbook you can type the following commands as an example:

```ansible
ansible-playbook playbooks/bootstrap.yaml --ask-pass --ask-become-pass
```

```
ansible-playbook playbooks/sites.yaml --ask-pass --ask-become-pass
```


> **Note**:
> At any circumstances, __DO NOT INJECT__ sensitive variable. Use vault storage where you can safely use secret keys.

## Contributing

Pull requests are welcome. For major changes, please open an issue first
to discuss what you would like to change.

Please make sure to update tests as appropriate.


## Authors

[@mirkolantieri](https://github.com/mirkolantieri)

## Badges

![Ansible](https://img.shields.io/badge/ansible-%231A1918.svg?style=for-the-badge&logo=ansible&logoColor=white)

![Fedora](https://img.shields.io/badge/Fedora-294172?style=for-the-badge&logo=fedora&logoColor=white)

[![MIT License](https://img.shields.io/badge/License-MIT-green.svg)](https://choosealicense.com/licenses/mit/)

## License

[MIT](./LICENSE)