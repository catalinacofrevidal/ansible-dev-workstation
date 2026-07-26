<div align="center">

<h1 align="center">
  Ansible Dev Workstation
</h1>

<hr>

<p>
  <a href="https://gitlab.com/catalinacofrevidal/ansible-dev-workstation/-/blob/main/README.md?ref_type=heads"><img alt=Readme in English src=https://img.shields.io/badge/readme-english-blue?style=for-the-badge></a>
  <a href="https://gitlab.com/catalinacofrevidal/ansible-dev-workstation/-/blob/main/README.es.md?ref_type=heads"><img alt=Readme in Spanish src=https://img.shields.io/badge/readme-spanish-blue?style=for-the-badge></a><br>
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/badge/License-GPLv3-blue?style=for-the-badge&logo=gnu"></a>
  <a href="https://gitlab.com/catalinacofrevidal/ansible-dev-workstation/-/pipelines"><img alt="GitLab Pipeline Status" src="https://img.shields.io/gitlab/pipeline-status/catalinacofrevidal%2Fansible-dev-workstation?style=for-the-badge&logo=gitlab"></a>
  <a href="https://gitlab.com/catalinacofrevidal/ansible-dev-workstation/-/tags"><img alt="Latest Tag" src="https://img.shields.io/gitlab/v/tag/catalinacofrevidal%2Fansible-dev-workstation?sort=semver&style=for-the-badge&logo=semver"></a>
</p>

Collection of Ansible roles for bootstrapping and configuring Ubuntu or Fedora workstations for development.

<hr>

</div>

## Roles

- **roles/user**
  - User creation and configuration.
  - Installation and configuration of Zsh with Oh My Zsh, powerlevel10k and plugins.
- **roles/tools**
  - Installation and configuration of tools:
    - Ansible
    - Docker, Kubectl, minikube
    - Go, Python, pipx
    - Ruby
    - Maven, nvm
    - Vagrant, VirtualBox
    - VSCode, Terminator
    - Utilities

## Variables

- **Kubernetes Version**: `tools_k8s_version`. Default 1.36.
- **Java Version**: `tools_java_version`. Default 25.
- **Maven Version**: `tools_maven_version`. Default 3.9.16.
- **nvm Version**: `tools_nvm_version`. Default 0.40.6.
- **Common Utilities**: `tools_common_utils`. By default includes:
  - jq
  - curl
  - git
  - wget
  - unzip
  - gcc
  - zsh
  - bash
  - cmake
  - make
  - vim
  - terminator
  - shutter
  - telnet
  - net-tools
  - desktop-file-utils
  - traceroute
  - acl
- **OS-specific Utilities**:
  - **Fedora**: `tools_fedora_utils`. By default includes:
    - dnf-plugins-core
  - **Ubuntu**: `tools_ubuntu_utils`. By default includes:
    - apt-transport-https
    - ca-certificates
    - gnupg
- Other variables in the `secrets.yml` file.

## Secrets

- Secrets template: `secrets-base.yml`.
- Use **Ansible Vault** to encrypt `secrets.yml`.
- A GitHub Token will be required, generate at: [Personal Access Token - GitHub](https://github.com/settings/personal-access-tokens)

  ```bash
  cp secrets-base.yml secrets.yml
  ## Modify secrets.yml with real values
  ansible-vault encrypt secrets.yml
  ```

## Usage

- Run the playbook:

  ```bash
  ansible-playbook -c local local-install.yml --extra-vars="@secrets.yml" --ask-vault-pass --ask-become-pass
  ```

## Testing

- For testing:

  ```bash
  vagrant up --provision
  ```

## License

This project is licensed under the GNU General Public License v3.0. See the [LICENSE](LICENSE) file for the full text.

Copyright (C) 2026 Catalina Cofré Vidal
