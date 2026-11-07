# DevOps Learning Guides

Practical setup notes for the infrastructure and CI tools used in a Java deployment pipeline.

<p>
  <a href="https://buymeacoffee.com/lucky_1uck">
    <img src="https://img.shields.io/badge/Support_the_project-FFDD00?style=for-the-badge&amp;logo=buymeacoffee&amp;logoColor=black" alt="Support the project" width="260" height="40">
  </a>
</p>

## Start here

Follow the guides in the order that matches the environment you are building:

| Step | Guide | Covers |
| --- | --- | --- |
| 1 | [Set up an EC2 instance](AWS%20EC2/EC2_Setup.md) | AWS virtual-machine setup |
| 2 | [Connect through SSH](AWS%20EC2/Connect_to_EC2_via_SSH.md) | Remote access |
| 3 | [Set up Docker](Docker/Docker_Setup.md) | Container tooling |
| 4 | [Set up Jenkins](Jenkins/Jenkins_Setup.md) | CI server installation |
| 5 | [Connect Jenkins to Git](Jenkins/Jenkins_Git_Integration.md) | Repository integration |
| 6 | [Connect Jenkins to Maven](Jenkins/Jenkins_Maven_Integration.md) | Java build integration |

## Scope

This repository is a collection of Markdown guides and supporting screenshots.
It is not an executable infrastructure template or a one-command deployment.
The checked-in guides cover EC2, Docker and Jenkins; Kubernetes and Terraform
are part of the broader pipeline topic rather than implemented modules here.

The notes reflect the tools and environments used when the exercises were
written. Adapt instance details, operating-system commands and tool versions to
your own environment.

## Related example

[Hello](https://github.com/Sunagatov/Hello) is the small Spring Boot application
used with the CI/CD article and deployment exercises.

## Contributing

Keep each guide focused on one setup task. Include prerequisites, commands and
the expected result, and keep screenshots beside the guide they support.

## License

See [LICENSE](LICENSE).

## ☕ Support the project

If this project helps you learn or build, you can support its development.

<p>
  <a href="https://buymeacoffee.com/lucky_1uck">
    <img src="https://img.shields.io/badge/Support_the_project-FFDD00?style=for-the-badge&amp;logo=buymeacoffee&amp;logoColor=black" alt="Support the project" width="260" height="40">
  </a>
</p>
