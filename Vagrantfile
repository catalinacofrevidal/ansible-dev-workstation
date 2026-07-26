Vagrant.configure('2') do |config|
  config.vm.define 'fedora' do |fedora|
    fedora.vm.box = 'cloud-image/fedora-43'
    fedora.vm.hostname = 'fedora'
    fedora.vm.network 'private_network', ip: '192.168.100.10'
    fedora.vm.disk :disk, size: "20GB", primary: true
    fedora.vm.provider 'virtualbox' do |vb|
      vb.memory = '4096'
    end
    fedora.vm.provision 'shell', inline: <<-SHELL
      ip route replace default via 10.0.2.2
    SHELL
    fedora.vm.provision 'ansible' do |ansible|
      ansible.playbook = 'local-install_test.yml'
      ansible.inventory_path = 'inventory_test.yml'
      ansible.vault_password_file = 'pass'
      ansible.raw_arguments = ['--extra-vars=@secrets.yml']
    end
  end

  config.vm.define 'ubuntu' do |ubuntu|
    ubuntu.vm.box = 'cloud-image/ubuntu-26.04'
    ubuntu.vm.hostname = 'ubuntu'
    ubuntu.vm.network 'private_network', ip: '192.168.100.20'
    ubuntu.vm.disk :disk, size: "20GB", primary: true
    ubuntu.vm.provider 'virtualbox' do |vb|
      vb.memory = '4096'
    end
    ubuntu.vm.provision 'ansible' do |ansible|
      ansible.playbook = 'local-install_test.yml'
      ansible.inventory_path = 'inventory_test.yml'
      ansible.vault_password_file = 'pass'
      ansible.raw_arguments = ['--extra-vars=@secrets.yml']
    end
  end
end
