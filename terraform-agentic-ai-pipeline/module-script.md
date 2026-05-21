# Module Authoring Workflow

The purpose of this workflow is to create reusable Terraform modules with direct provider resources (not module wrappers), secure defaults, and comprehensive tests. For more information on what this workflow does and produces, reference the [`getting_started.md`](./terraform-agentic-workflows/docs/getting_started.md) file. To best showcase this workflow, use the following script:

1. Follow the setup steps in the [`getting_started.md`](./terraform-agentic-workflows/docs/getting_started.md) file. Starting at the **Prerequisites** heading.
    > **IMPORTANT**: ensure you've started a dev container to complete this workflow.

    - **NOTE:** upon opening the dev container to utilize this workflow, authenticate into GitHub by running the following command and inputting your IBM GitHub credentials:

        ```bash,copy
        gh auth login
        ```

    - When prompted, use the GitHub Enterprise option, supplying `github.ibm.com` as the host.

1. To go through this workflow, adopt the narrative of being a Junior Developer who does not have a lot of Terraform experience, but you need to write a Terraform configuration to standardize your company's deployment of VPCs.

1. Start by initiating the Copilot CLI (logging in with your HashiCorp credentials):

    ```bash,copy
    copilot
    ```

1. With the Copilot CLI initiated, run the following command:

    ```bash,copy
    /tf-module-plan
    ```

1. You will be prompted with questions like the following. Please supply answers similarly *(disclaimer: due to the nature of AI coding assistants, prompts may vary)*:
    - Q: What module name should I use for this feature?
        - A: vpc
    - Q: Which Terraform provider is this module for?
        - A: aws
    - Q: In one sentence, what should the module create or manage?
        - A: create a VPC per environment with its own non-overlapping CIDR block and no Transit Gateway or complex hub-and-spoke routing
    - Q: Which security defaults should be mandatory in the design?
        - A: Custom - I will specify the required controls

1. After supplying answers to the prompts, the coding agent will do some work; including creating a GitHub issue and feature branch for the work it's about to complete.
    - **NOTE:** you will periodically have to approve GitHub CLI commands for creating and updating the GitHub issue and creating the feature branch.

1. Because we told the agent we would specify required controls for this module, you will be prompted to enter more information about your VPC module. Supply the following information:

    ```text,copy
    In a single sandbox AWS account, use one VPC per environment (for example dev, test, prod), each with its own non-overlapping CIDR block and no Transit Gateway or complex hub-and-spoke routing. This keeps network isolation clear at the VPC boundary while remaining simple to manage and reason about when you are experimenting or running lower-risk workloads. Within each environment VPC, create public and private subnets across two or three Availability Zones, placing internet-facing components such as Application Load Balancers and NAT gateways in the public subnets, and application instances, containers, and databases in the private subnets. Route tables are configured so private subnets have outbound internet access only through NAT gateways, and all access between tiers is controlled by security groups and NACLs, giving you a straightforward yet production-aligned pattern for sandbox deployments. Allow to provide parameters (with reasonable defaults) for:
        - AWS region
        - Environment name / stage
        - VPC CIDR block per environment, plus lists of public and private subnet CIDRs.
        - Availability Zones to use (for example ["ca-central-1a","ca-central-1b","ca-central-1d"])
        - Common tagging and naming inputs: project or application name, owner/team, cost center, compliance domain
    ```

    - You may be prompted with specific questions like the following. Provide the corresponding answers:
        - Q: How should the module handle per-environment CIDR allocation?
            - A: Open to either - Design can support both explicit and derived approaches
        - Q: What subnet layout should the default design target?
            - A: VPC CIDR block per environment, plus lists of public and private subnet CIDRs.
        - Q: What should the default outbound strategy be for private subnets?
            - A: Within each environment VPC, create public and private subnets across two or three Availability Zones, placing internet-facing components such as Application Load Balancers and NAT gateways in the public subnets, and application instances, containers, and databases in the private subnets. Route tables are configured so private subnets have outbound internet access only through NAT gateways, and all access between tiers is controlled by security groups and NACLs, giving you a straightforward yet production-aligned pattern for sandbox deployments.
        - Q: Which security defaults must be built into the design?
            - A: Enable VPC Flow Logs to CloudWatch, Disable IPv6 by default, Enable DNS support and hostnames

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
    /tf-module-implement <plan directory>
    ```

    - **NOTE:** periodic approvals of Terraform or GitGub commands might be necessary during this phase.

1. As part of the Terraform code that gets generated, validation files will be created with `PASS`/`FAIL` statuses. The agent will go through the process of validating and testing the module it creates on it's own - fixing issues it detects along the way.

1. Once all validation checks pass, a pull request will be created from the feature branch containing the code generated for your VPC module.

1. Congrats! You used the Module Authoring Workflow to generate a Terraform module for your company's preferred way of deploying VPCs.
