# Manual KVM vs. Terraform libvirt
| Manual KVM (mod 1)                  | Terraform libvirt (mod 3)           |
|-------------------------------------|-------------------------------------|
| Run virt-install with many flags    | Declarative HCL in .tf files        |
| Manual networking configuration     | State tracking in terraform.tfstate |
| Manual storage pool management      | terraform plan before apply         |
| No record of what you created       | Reproducible with terraform apply   |
| Rebuild by typing the command again | Version-controlled infrastructure   |

## libvirt resource model
* `libvirt_volume` - A disk image (qcow2)
* `libvirt_domain` - A virtual machine
* `libvirt_network` - A virtual network