# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|

  # Increase boot timeout
  config.vm.boot_timeout = 600

  # ==========================
  # WEB SERVER
  # ==========================
  config.vm.define "web" do |web|

    web.vm.box = "ubuntu/jammy64"
    web.vm.hostname = "web-server"

    web.vm.network "private_network",
      ip: "192.168.56.10"

    web.vm.provider "virtualbox" do |vb|
      vb.memory = "1024"
      vb.cpus = 1
    end

  end


  # ==========================
  # DATABASE SERVER
  # ==========================
  config.vm.define "db" do |db|

    db.vm.box = "ubuntu/jammy64"
    db.vm.hostname = "db-server"

    db.vm.network "private_network",
      ip: "192.168.56.11"

    db.vm.provider "virtualbox" do |vb|
      vb.memory = "1024"
      vb.cpus = 1
    end

  end

end