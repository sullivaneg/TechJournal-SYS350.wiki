# Docker Compose vs. Terraform Comparison
| Docker Compose                   | Terraform                          |
|----------------------------------|------------------------------------|
| Single docker-compose.yml file   | Multiple .tf files                 |
| YAML syntax                      | HCL Syntax                         |
| Quick to write and read          | More verbose but more powerful     |
| docker compose up --scale web=10 | count with unique names and ports  |
| No state tracking                | State in terraform.tfstate         |
| No plan/apply workflow           | terraform plan before every change |