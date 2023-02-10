# Why i need to run 3 times `terraform destroy` till all resources will be destroyed?

My **terraform** can be found [here](https://github.com/iurietopor/azure-with-terraform/tree/linux-vm/linux-vm-learn-terraform)


### Show how it look like
1. *1th time.* [**Full log of this step here**](https://github.com/iurietopor/expert_octo_train/blob/temp_terr_destroy/1_terraform_destroy.txt)
    - `terraform destroy`
        > ![1_terraform_destroy](https://user-images.githubusercontent.com/60826661/218027743-be435ec3-9bc6-4eee-bde9-ed95fe30ac89.png)
  
    - Plan: 12 to destroy. Ask me for confirmation
        > ![1_12_to_destroy](https://user-images.githubusercontent.com/60826661/218028657-f82d70d7-a581-4b23-9264-f731a3091507.png)

    - 1th Error
        > ![1_error](https://user-images.githubusercontent.com/60826661/218030960-ce271a24-8658-474a-873b-cf6296b47f8b.png)
    
    - Check *Resource_Group_Name* from *terraform_destroy_plan*:
        > ![rg_name](https://user-images.githubusercontent.com/60826661/218030815-d70f3e80-3ee4-4348-aa90-56b6c0c6a934.png)

    - Check on **Azure** - *Resource Group* is still alive
        > ![Azure_1](https://user-images.githubusercontent.com/60826661/218033354-c739dc9a-311d-4cb5-b02f-d727fdbcb623.png)

2. *2th time.* [**Full log of this step here**](https://github.com/iurietopor/expert_octo_train/blob/temp_terr_destroy/2_terraform_destroy.txt)
    - `terraform destroy`
        > ![2_terr_destroy](https://user-images.githubusercontent.com/60826661/218035408-7d8f4c62-6d2b-4538-a313-0b833ded9f1d.png)

    - Plan: 7 to destroy. Ask me for confirmation
        > ![2_7_to_destroy](https://user-images.githubusercontent.com/60826661/218035612-d64d40da-faed-4f42-97d6-93a044cad64d.png)

    - 2th Error
        > ![2_error](https://user-images.githubusercontent.com/60826661/218035777-c4921db1-087f-489c-bc5a-3f53a3371d10.png)

    
    - Check on **Azure** - *Resource Group* is still alive:
        > ![2_Azure](https://user-images.githubusercontent.com/60826661/218036032-e235e5a7-43fb-4f22-9ce7-51055c1d866c.png)

3. *3th time.* [**Full log of this step here**](https://github.com/iurietopor/expert_octo_train/blob/temp_terr_destroy/3_terraform_destroy.txt)
    - `terraform destroy`
        > ![3_terr_destroy](https://user-images.githubusercontent.com/60826661/218037261-5af424f8-d9be-4648-ac41-171fc8c8960b.png)
  
    - Plan: 3 to destroy. Ask me for confirmation
        > ![3_3_to_destroy](https://user-images.githubusercontent.com/60826661/218037383-fabb2829-712e-457b-803c-f3fe2365e8bf.png)

    - Hallelujah! No Errors - **Destroy complete!**
        > ![3_destroy_complete](https://user-images.githubusercontent.com/60826661/218037506-f687842a-e81e-4acb-8fd4-0bab804800bd.png)

    - Check on **Azure** - *Resource Group* finally died. 
        > ![3_Azure](https://user-images.githubusercontent.com/60826661/218037901-16ed9efb-4afb-4073-9f36-d329bdfc299b.png)


### What i found about this

* Answer to some similar question on [**stackoverflow**](https://stackoverflow.com/a/59954903)

---