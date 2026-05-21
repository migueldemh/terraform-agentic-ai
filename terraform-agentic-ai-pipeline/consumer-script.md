# Consumer Provisioning Workflow

The purpose of this workflow is to compose infrastructure from private registry modules and deploy them to HCP Terraform. For more information on what this workflow does and produces, reference the [`getting_started.md`](./terraform-agentic-workflows/docs/getting_started.md) file. To best showcase this workflow, use the following script:

1. (Prerequisite) Publish the following modules to the HCP Terraform private registry within the organization you supplied from the `getting_started.md` process. It is recommended to fork the following repositories into your personal GitHub account and publish the modules sourced from there:
    - [AWS VPC](https://github.com/terraform-aws-modules/terraform-aws-vpc)
    - [AWS EC2 Instance](https://github.com/terraform-aws-modules/terraform-aws-ec2-instance)
    - [AWS S3 Bucket](https://github.com/terraform-aws-modules/terraform-aws-s3-bucket)

1. Follow the setup steps in the [`getting_started.md`](./terraform-agentic-workflows/docs/getting_started.md) file. Starting at the **Prerequisites** heading.
    > **IMPORTANT:** before starting the dev container, ensure your Docker Desktop settings meet the following requirements:
    > - CPU Limit = 10
    > - Memory Limit = 24.3 GB
    > - Swap = 3 GB
    > - Disk usage limit = 256 GB
    > 
    > Once the above requirements are met, ensure you've started a dev container to complete this workflow.

    - **NOTE:** upon opening the dev container to utilize this workflow, authenticate into GitHub by running the following command and inputting your IBM GitHub credentials:

        ```bash,copy
        gh auth login
        ```

    - When prompted, use the GitHub Enterprise option, supplying `github.ibm.com` as the host.

1. To go through this workflow, adopt the narrative of being an Application Developer who wants to provision infrastructure for an application their developing that follows their company's best practices and standards.

1. Start by initiating the Copilot CLI (logging in with your HashiCorp credentials):

    ```bash,copy
    copilot
    ```

1. With the Copilot CLI initiated, run the following command:

    ```bash,copy
    /tf-consumer-plan
    ```

1. You will be prompted with questions like the following. Please supply answers similarly *(disclaimer: due to the nature of AI coding assistants, prompts may vary)*:
    - Q: Which HCP Terraform project should be used?
        - A: sandbox (or project name of your choice)
    - Q: Which provider should be targeted?
        - A: aws
    - Q: What infrastructure should be provisioned?
        - A: A simple webapp using an EC2 instance, VPC, and S3 bucket
    - Q: Which modules to target?
        - A: Using the VPC, S3, and EC2 modules I published
    - Q: Which AWS credential patterns should the workspace use?
        - A: Static aws keys
    - Q: Which security defaults should be applied for the webapp?
        - A: Private EC2 + encrypted S3 + least-privilege IAM (Recommended)
    - Q: Should the webapp be reachable from the public internet or stay internal only inside the VPC?
        - A: Internal only (recommended)

1. After supplying answers to the prompts, the coding agent will do some work; including creating a GitHub issue and feature branch for the work it's about to complete.
    - **NOTE:** you will periodically have to approve GitHub CLI commands for creating and updating the GitHub issue and creating the feature branch.

1. After you provide the agent with sufficient information on what you want it to build, the research agents will spawn. There will likely be 4 agents that are running in parallel. This may take a few minutes for the research agents to complete their research.
    - **NOTE:** you might have to periodically approve agents to do research via MCP servers or external links.

1. Once the research agents complete, a design document will be generated as a result. Read through the design to ensure the specifications match what you have instructed the agent to do.
    - (Optional) Tell the agent you want to make some updates to the design around the following:

        ```text,copy
        Add more context around common tagging and naming inputs: project or application name, owner/team, cost center, compliance domain.
        ```

    - Once you're satisfied with the design document, approve the design.

1. Now that you have your design laid out clearly, implement the design in code and allow the Terraform code to be generated. Do so by running the following:

    ```bash,copy
    /tf-consumer-implement <plan directory>
    ```

    - **NOTE:** periodic approvals of Terraform or GitGub commands might be necessary during this phase.

1. The agent will generate test files and will validate the Terraform configuration by running `terraform fmt`, `terraform validate`, and `terraform test` commands. Once the tests and validations pass, the agent will also run `terraform plan` and `terraform apply` in the project and workspace names provided.

1. Once all tests and validation checks pass, a pull request will be created from the feature branch containing the code generated for your VPC module.

1. Congrats! You used the Consumer Provisioning Workflow to generate a Terraform configuration to deploy infrastructure written by your platform team.
