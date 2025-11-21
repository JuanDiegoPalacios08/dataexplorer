Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/jammy64"
  config.vm.synced_folder ".", "/vagrant"

  # Máquina web: Nginx
  config.vm.define "web" do |web|
    web.vm.hostname = "de-web-g1"
    web.vm.network "private_network", ip: "192.168.56.101"

    web.vm.provider "virtualbox" do |vb|
      vb.name = "DE-Web-G1"
      vb.memory = 1536
      vb.cpus = 2
    end
  end

  # Máquina de monitoreo: Prometheus + Grafana
  config.vm.define "monitoring" do |monitoring|
    monitoring.vm.hostname = "de-monitoring-g1"
    monitoring.vm.network "private_network", ip: "192.168.56.102"

    monitoring.vm.provider "virtualbox" do |vb|
      vb.name = "DE-Monitoring-G1"
      vb.memory = 4096
      vb.cpus = 2
    end
  end

  # Provisionamiento con Ansible dentro de cada VM (funciona en Windows)
  config.vm.provision "ansible_local" do |ansible|
    ansible.playbook = "/vagrant/ansible/playbook.yml"
    ansible.install = true
  end
end
