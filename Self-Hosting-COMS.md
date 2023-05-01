
## Reasons to self host

- There's a [Docker image](https://hub.docker.com/r/bcgovimages/common-object-management-service/) and [Helm chart](https://github.com/bcgov/common-object-management-service/blob/master/charts/coms/Chart.yaml) to help deploy COMS on OpenShift
- Your application uses a custom OIDC realm
- You just need a user-friendly, REST-based S3 client 'wrapper'
- You can configure COMS to suit your needs:
  - Refer to the different [Authentication Modes](https://github.com/bcgov/common-object-management-service/wiki/Deployment-Guide#authentication-modes)
  - Run COMS in minimal [No-DB Mode](https://github.com/bcgov/common-object-management-service/wiki/Deployment-Guide#database-modes)
  - Configure the default S3 bucket to use for all operations
  - Disable the strict [Privacy Mode](https://github.com/bcgov/common-object-management-service/wiki/Deployment-Guide#privacy-mode) to make object metadata searchable
- You want to modify COMS source code before running (it's a REST api built with NodeJS and Express)
- You want to be the custodians of the COMS database that contains user permissions and document metadata

## Getting started

To run COMS on your local computer see:

- [Application README](https://github.com/bcgov/common-object-management-service/blob/master/app/README.md)
- [Deployment Guide](https://github.com/bcgov/common-object-management-service/wiki/Deployment-Guide)
- [Docker Image](https://hub.docker.com/r/bcgovimages/common-object-management-service/)
- [GitHub repo](https://github.com/bcgov/common-object-management-service/)
- [API Specifiction](https://coms.api.gov.bc.ca/api/v1/docs)

## Contact us to find out more

COMS is developed by the [Common Services Team](https://bcgov.github.io/common-service-showcase/).<br />
Email: <NR.CommonServiceShowcase@gov.bc.ca><br />
Community help: [Rocket.Chat](https://chat.developer.gov.bc.ca/channel/nr-common-services-showcase)
