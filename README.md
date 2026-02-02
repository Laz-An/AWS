# AWS


terraform apply -var-file=../global.tfvars
 

terraform init -migrate-state -backend-config=../state.config
