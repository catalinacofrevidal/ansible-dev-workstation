# Ansible Local

Colección de roles para configuración base de equipos Ubuntu o Fedora para desarrollo y/o trabajo.

## Roles

- **roles/user**
  - Creación y configuración de usuario.
  - Instalación y configuración de Zsh con Oh My Zsh, powerlevel10k y plugins.
- **roles/tools**
  - Instalación y configuración de herramientas:
    - Ansible
    - Docker, Kubectl
    - Go, Python
    - Maven, nvm
    - Vagrant, VirtualBox
    - VSCode, Cursor, Obsidian, Terminator
    - Utilidades

## Variables

- **Versión de Kubernetes**: `tools_k8s_version`. Por defecto 1.35.
- **Versión de Java**: `tools_java_version`. Por defecto 25.
- **Versión de Maven**: `tools_maven_version`. Por defecto 3.9.12.
- **Versión de nvm**: `tools_nvm_version`. Por defecto 0.40.4.
- **Versión de Obsidian**: `tools_obsidian_version`. Por defecto 1.11.5.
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
  - wkhtmltopdf
  - shutter
  - telnet
  - net-tools
  - desktop-file-utils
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
