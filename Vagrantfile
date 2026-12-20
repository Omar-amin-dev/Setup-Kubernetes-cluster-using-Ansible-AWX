# -*- mode: ruby -*-
# vi: set ft=ruby :

required_plugins = %w[vagrant-vbguest vagrant-hostmanager]
required_plugins.each do |plugin|
  unless Vagrant.has_plugin?(plugin)
    puts "Plugin '#{plugin}' is not installed. Run: vagrant plugin install #{plugin}"
  end
end

MASTERS = {
  "master-1" => "192.168.56.30",
  "master-2" => "192.168.56.31",
  "master-3" => "192.168.56.32"
}
WORKERS = {
  "worker-1" => "192.168.56.33",
  "worker-2" => "192.168.56.34"
}

BOX        = "ubuntu/jammy64"
MASTER_RAM = 2048
WORKER_RAM = 4096
CPUS       = 2

Vagrant.configure("2") do |config|
  config.vm.boot_timeout = 800

  if Vagrant.has_plugin?("vagrant-hostmanager")
    config.hostmanager.enabled           = true
    config.hostmanager.manage_host       = true
    config.hostmanager.manage_guest      = true
    config.hostmanager.ignore_private_ip = false
    config.hostmanager.include_offline   = false
    config.hostmanager.auto_update       = false
  end

  MASTERS.each do |name, ip|
    config.vm.define name do |node|
      node.vm.box      = BOX
      node.vm.hostname = name
      node.vm.network "private_network", ip: ip
      node.vm.provider "virtualbox" do |vb|
        vb.name   = "k8s-#{name}"
        vb.cpus   = CPUS
        vb.memory = MASTER_RAM
        vb.gui    = false
        vb.customize ["modifyvm", :id, "--groups", "/k8s-cluster"]
        vb.customize ["modifyvm", :id, "--paravirtprovider", "default"]
      end
      if Vagrant.has_plugin?("vagrant-vbguest")
        node.vbguest.auto_update = false
      end
    end
  end

  WORKERS.each do |name, ip|
    config.vm.define name do |node|
      node.vm.box      = BOX
      node.vm.hostname = name
      node.vm.network "private_network", ip: ip
      node.vm.provider "virtualbox" do |vb|
        vb.name   = "k8s-#{name}"
        vb.cpus   = CPUS
        vb.memory = WORKER_RAM
        vb.gui    = false
        vb.customize ["modifyvm", :id, "--groups", "/k8s-cluster"]
        vb.customize ["modifyvm", :id, "--paravirtprovider", "default"]
      end
      if Vagrant.has_plugin?("vagrant-vbguest")
        node.vbguest.auto_update = false
      end
    end
  end
end