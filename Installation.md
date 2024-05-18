## _Required Packages for Installation_
### Debian/Ubuntu

#### Install KVM, QEMU and virt-manager
``$ sudo apt update``

``$ sudo apt install qemu libvirt-daemon-system libvirt-clients bridge-utils virt-manager ovmf``

#### Enable QEMU/KVM
``$ sudo systemctl enable libvirtd``

``$ sudo systemctl start libvirtd``

#### Add users to libvirt Group
``$ sudo useradd -g $USER libvirt``

``$ sudo useradd -g $USER libvirt-kvm``

### Fedora/Redhat
#### Install KVM, QEMU and virt-manager
``$ sudo dnf install -y libvirt-devel virt-top libguestfs-tools guestfs-tools``

#### Enable QEMU/KVM
``$ sudo systemctl enable libvirtd``

``$ sudo systemctl start libvirtd``

### Arch/Manjaro

#### Install KVM, QEMU and virt-manager
``$ sudo pacman -S virt-manager qemu vde2 ebtables dnsmasq bridge-utils openbsd-netcat``

#### Enable QEMU/KVM
``$ sudo systemctl enable libvirtd.service``

``$ sudo systemctl start libvirtd.service``