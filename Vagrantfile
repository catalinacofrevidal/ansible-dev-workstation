Vagrant.configure('2') do |config|
  config.vm.define 'fedora' do |fedora|
    fedora.vm.box = 'bento/fedora-42'
    fedora.vm.hostname = 'fedora'
    fedora.vm.network 'private_network', ip: '192.168.100.10'
    fedora.vm.provider 'virtualbox' do |vb|
      vb.memory = '4096'
    end
    fedora.vm.provision 'shell', inline: <<-SHELL
      INTERFACE=$(nmcli device status | awk '$2=="ethernet" && $3=="connected" {print $1; exit}')
      echo "Configurando DNS en $INTERFACE"
      resolvectl dns $INTERFACE 8.8.8.8 1.1.1.1
      resolvectl domain $INTERFACE "~."

      dnf install -y python3-libdnf5
    SHELL
    fedora.vm.provision 'ansible' do |ansible|
      ansible.playbook = 'local-install.yml'
      ansible.vault_password_file = 'pass'
      ansible.raw_arguments = ['--extra-vars=@secrets.yml']
    end
  end

  config.vm.define 'ubuntu' do |ubuntu|
    ubuntu.vm.box = 'bento/ubuntu-24.04'
    ubuntu.vm.hostname = 'ubuntu'
    ubuntu.vm.network 'private_network', ip: '192.168.100.20'
    ubuntu.vm.provider 'virtualbox' do |vb|
      vb.memory = '4096'
    end
    ubuntu.vm.provision "shell", inline: <<-SHELL
      echo 'nameserver 8.8.8.8' | sudo tee /etc/resolv.conf
      echo 'nameserver 8.8.4.4' | sudo tee -a /etc/resolv.conf
    SHELL
    ubuntu.vm.provision 'ansible' do |ansible|
      ansible.playbook = 'local-install.yml'
      ansible.vault_password_file = 'pass'
      ansible.raw_arguments = ['--extra-vars=@secrets.yml']
    end
  end
end