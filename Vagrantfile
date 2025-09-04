# Vagrantfile for a simple Windows VM

Vagrant.configure("2") do |config|
  # Specify the box you want to use (Windows 10 in this case)
  config.vm.box = "gusztavvargadr/windows-10"

  # Set the provider to VirtualBox
  config.vm.provider "virtualbox" do |vb|
    # Adjust the VM's name
    vb.name = "WindowsVM"

    # Set the number of CPUs and amount of memory
    vb.memory = "4096"  # 4GB of RAM
    vb.cpus = 2         # 2 CPUs

    # Optional: Configure the display resolution (default is 1024x768)
    vb.gui = true  # Enable the GUI for the VM
  end

  # Forward ports (optional)
  config.vm.network "forwarded_port", guest: 80, host: 8080

  # Set the VM to be private (no external network access)
  config.vm.network "private_network", type: "dhcp"

  # Optionally, you can use a shared folder to share files between the host and guest
  # config.vm.synced_folder "./shared_folder", "/vagrant_data"
end
