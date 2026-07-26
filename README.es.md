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

Colección de roles Ansible para bootstrap y configuración de workstations Ubuntu o Fedora orientadas a desarrollo.

<hr>

</div>

## Roles

- **roles/user**
  - Creación y configuración de usuario.
  - Instalación y configuración de Zsh con Oh My Zsh, powerlevel10k y plugins.
- **roles/tools**
  - Instalación y configuración de herramientas:
    - Ansible
    - Docker, Kubectl, minikube
    - Go, Python, pipx
    - Ruby
    - Maven, nvm
    - Vagrant, VirtualBox
    - VSCode, Terminator
    - Utilidades

## Variables

- **Versión de Kubernetes**: `tools_k8s_version`. Por defecto 1.36.
- **Versión de Java**: `tools_java_version`. Por defecto 25.
- **Versión de Maven**: `tools_maven_version`. Por defecto 3.9.16.
- **Versión de nvm**: `tools_nvm_version`. Por defecto 0.40.6.
- **Utilidades comunes**: `tools_common_utils`. Por defecto incluye:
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
- **Utilidades por OS**:
  - **Fedora**: `tools_fedora_utils`. Por defecto incluye:
    - dnf-plugins-core
  - **Ubuntu**: `tools_ubuntu_utils`. Por defecto incluye:
    - apt-transport-https
    - ca-certificates
    - gnupg
- Otras variables en archivo `secrets.yml`.

## Secrets

- Template de secretos: `secrets-base.yml`.
- Usar **Ansible Vault** para cifrar `secrets.yml`.
- Sera requerido un GitHub Token, generar en: [Personal Access Token - GitHub](https://github.com/settings/personal-access-tokens)

  ```bash
  cp secrets-base.yml secrets.yml
  ## Modificar secrets.yml con valores reales
  ansible-vault encrypt secrets.yml
  ```

## Uso

- Ejecutar el playbook:

  ```bash
  ansible-playbook -c local local-install.yml --extra-vars="@secrets.yml" --ask-vault-pass --ask-become-pass
  ```

## Testing

- Para pruebas:

  ```bash
  vagrant up --provision
  ```

## Licencia

Este proyecto está licenciado bajo la GNU General Public License v3.0. Vea el archivo [LICENSE](LICENSE) para el texto completo.

Copyright (C) 2026 Catalina Cofré Vidal
