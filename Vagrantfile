# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/focal64"

  config.vm.network "forwarded_port", guest: 80, host: 8080, auto_correct: true

  config.vm.provider "virtualbox" do |vb|
    vb.name = "vagrant-test"
    vb.memory = 1024
    vb.cpus = 2
  end

  config.vm.provision "shell", inline: <<-SHELL
    set -e
    sudo apt-get update -y
    sudo apt-get install -y nginx curl
    echo "<h1>Vagrant test OK</h1>" | sudo tee /var/www/html/index.nginx-debian.html
    sudo systemctl enable nginx
    sudo systemctl restart nginx
  SHELL
end
