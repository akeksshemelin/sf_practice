Vagrant.configure("2") do |config|
  config.vm.box = "hashicorp/bionic64"
  config.vm.hostname = "proj10"
  config.vm.network "forwarded_port", guest: 8000, host: 58000, auto_correct: true

  config.vm.provider "virtualbox" do |vb|
    vb.name = "proj10"
    vb.memory = 1024
    vb.cpus = 2
  end

  config.vm.provision "file", source: "scripts.txt", destination: "/home/vagrant/scripts.txt"

  config.vm.provision "shell", inline: <<-SHELL
    set -eux
    export DEBIAN_FRONTEND=noninteractive
    apt-get update -y
    apt-get install -y python3 python3-pip python3-venv build-essential libpq-dev python3-dev
    python3 -m pip install --upgrade pip setuptools wheel
    python3 -m pip install psycopg2 Django
    chown vagrant:vagrant /home/vagrant/scripts.txt
  SHELL
end
