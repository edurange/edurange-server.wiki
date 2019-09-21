The class [`TerraformScenario`](https://github.com/edurange/edurange-server/blob/terraform-provider/app/models/terraform_scenario.rb) invokes terraform for edurange server and defines the interface between the two.

To "start" a scenario, edurange invokes [`terraform apply`](https://www.terraform.io/docs/commands/apply.html).
If the exit status is 0, the scenario status is set to "started", otherwise set to "error."

To stop a scenario edurange invokes [`terraform destroy`](https://www.terraform.io/docs/commands/apply.html).
If the exit status is 0, the scenario status is set to "stopped", otherwise set to "error."

Terraform configurations have input variables and outputs.
Input variables and output values should be the entire interface between edurange server and terraform.
That is:
* terraform should get everything it needs to know from edurange-server via input variables, and
* edurange-server should get everything it needs to know from terraform via output values

## [Input Variables](https://www.terraform.io/docs/configuration/variables.html)

For example, here is an input variable we use.

```hcl
variable "students" {
  type = list(object({
    login                  = string,
    password               = object({ plaintext = string, hash = string })
  }))
  description = "list of players in student group"
}
```
This allows the scenario to be parameterized with a list of players in a group called students.
We currently do this by generating a json file with the variables into the terraform working directory.
For example,
```json
{
  "students": [
    {
      "login": "student",
      "password": {
        "plaintext": "password",
        "hash": "$6$insxYGOV1o3ISZtE$4Qhbei1yxNjfkm7q5Q9tHI5wCXUKBh1Qj42Vxb/RziuWyxDm5Lwv3/Xi/bH8j2vTmJ0EdVtXln6llQ.3v/7t51"
      }
    }
  ]
}


```

## [Output Values](https://www.terraform.io/docs/configuration/outputs.html)



And here is an output variable
```hcl
output "instances" {
  value = [{
    name = "home"
    ip_address_public  = aws_instance.home.public_ip
    ip_address_private = aws_instance.home.private_ip
  }]
}
```
This allows edurange server to know about the public and private ip address of an instance after it has been created.
By invoking `terraform output -json` we may get something like:
```json
{
  "instances": {
    "sensitive": false,
    "type": [
      "tuple",
      [
        [
          "object",
          {
            "ip_address_private": "string",
            "ip_address_public": "string",
            "name": "string"
          }
        ]
      ]
    ],
    "value": [
      {
        "ip_address_private": "18.144.45.121",
        "ip_address_public": "18.144.45.121",
        "name": "home"
      }
    ]
  }
}
```
edurange can parse these outputs to update its model of the scenario.